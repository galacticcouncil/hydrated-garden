---
{"dg-publish":true,"permalink":"/wiki/note-ice-oif-integration/","title":"ICE ↔ OIF / ERC-7683 integration analysis","tags":["intents","cross-chain","erc-7683","solvers","analysis","evm"],"dgShowBacklinks":true,"dgShowLocalGraph":true,"dgShowInlineTitle":true,"dgShowFileTree":true,"dgShowToc":true,"dg-note-properties":{"type":"note","title":"ICE ↔ OIF / ERC-7683 integration analysis","tags":["intents","cross-chain","erc-7683","solvers","analysis","evm"],"source_count":0,"last_updated":"2026-05-27"}}
---


# ICE ↔ OIF / ERC-7683 integration analysis

**TL;DR:** Is [[wiki/ice\|ICE]] compatible with the [[wiki/oif\|OIF / ERC-7683]] standard, and how hard would it be to follow the standard to open Hydration to more (external) solvers? **Architecturally: highly compatible, and ~70% of the hard plumbing already ships in the runtime.** Effort is **moderate** for "Hydration as an OIF endpoint" and **larger** for deeply fusing ICE's native intent format with ERC-7683.

> **Provenance / confidence:** Hydration-side claims are grounded in this vault (pointers below). The OIF/ERC-7683 side is general-knowledge (see [[wiki/oif\|oif]] provenance note). ICE's actual intent struct, solver-auction mechanism, and settlement model are **not documented in the vault**, so the Mode B estimate is softer than the Mode A one.

## Conceptual alignment

Both are intent systems: user declares a desired outcome, third-party solvers compete to fill, execution is decoupled from expression. ICE's framing ("users express desired outcomes; the protocol finds optimal execution paths") *is* the ERC-7683 model. [[wiki/pallet-broadcast\|pallet-broadcast]] already reserves both `Solver(u32)` and `ICE(u32)` `ExecutionType` frames, so trade-event accounting was built anticipating solver-driven and ICE-driven fills.

## What already exists in the runtime

| OIF / ERC-7683 needs | Hydration already has | Pointer |
|---|---|---|
| Host Solidity settler contracts | Full Frontier EVM, chainId `222_222` | [[wiki/hydration-precompiles\|hydration-precompiles]], [[wiki/pallet-frontier\|pallet-frontier]] |
| Tokens as ERC-20 | Every registered asset auto-wrapped as ERC-20 precompile (`0x000100…assetId`) | [[wiki/hydration-precompiles\|hydration-precompiles]] |
| Fill must hit real liquidity | **Dispatch precompile (`0x0401`)** — execute any Substrate call from EVM, origin-mapped | [[wiki/hydration-precompiles\|hydration-precompiles]] |
| Solver capital efficiency | ERC-3156 FlashLoanReceiver precompile | [[wiki/hydration-precompiles\|hydration-precompiles]] |
| Gasless / permit auth | CallPermit (EIP-712) precompile | [[wiki/hydration-precompiles\|hydration-precompiles]] |
| Cross-chain settlement/attestation | XCM + Snowbridge (ETH, trust-minimized) + Wormhole | [[wiki/snowbridge\|snowbridge]], [[wiki/wormhole\|wormhole]], [[wiki/xcm\|xcm]] |
| A working permissionless solver pattern | `pallet-otc-settlements`: off-chain workers scan orders, binary-search optimal fill, reverse-route, profit-gate, dispatch unsigned extrinsics | [[wiki/pallet-otc-settlements\|pallet-otc-settlements]] |
| Route/fill computation | `route-suggester` (Rust) / `smart-order-router` (BFS multi-hop) | [[wiki/route-suggester\|route-suggester]], [[wiki/smart-order-router\|smart-order-router]] |

**Keystone:** the Dispatch precompile. A stock ERC-7683 `OutputSettler` deployed on Hydration's EVM can route its `fill()` through `0x0401` into [[wiki/pallet-route-executor\|pallet-route-executor]] → Omnipool, so a standard settler fills against *native* liquidity. Most chains build this from scratch; here it exists.

## Two integration modes

**Mode A — Hydration as an OIF endpoint (settlement / liquidity venue). *Moderate effort.***
Deploy reference ERC-7683 Input/OutputSettler contracts on Hydration's EVM; wire fill execution to the Dispatch precompile + route-executor; emit standard `Open`/`Filled` events as an order feed; pick an attestation path (Snowbridge is the natural ETH leg). Payoff: **any existing OIF solver works against Hydration with near-zero Hydration-specific code.** Fastest route to "open to more solvers."

**Mode B — ICE speaks ERC-7683 natively. *Larger effort.***
Make ICE's native intent format translatable to/from a `ResolvedCrossChainOrder` (`maxSpent` / `minReceived` / `fillInstructions`) at the runtime level, plus an order-ID and settlement-reconciliation scheme so external solvers fill ICE intents and ICE fills external ones. Needs a runtime adapter mapping ICE intent data ↔ `orderData`.

## Opening to more solvers — specifics

Hydration is already permissionless-solver-friendly (`otc-settlements` lets anyone fill+arb, gated by economics not allowlist). To extend to standard external solvers:

- **Discovery** — emit standardized open-order events (settler EVM logs or [[wiki/pallet-broadcast\|pallet-broadcast]]) so off-the-shelf solvers can subscribe.
- **Permissionless fill** — a `fill`/`settle` path gated by economic checks + spam protection (reuse the unsigned-extrinsic validator pattern from `otc-settlements`; mind `MAX_STACK_SIZE = 16` on the broadcast context stack).
- **ABI conformance** — exposing the standard settler ABI drops solver onboarding cost to ~zero; a bespoke ICE solver SDK is far more friction. This is the strongest argument for following the standard rather than rolling your own.

## The genuinely hard parts / unknowns

1. **Cross-chain finality vs. fill deadlines** — reconciling Substrate finality + bridge latency (Snowbridge/Wormhole) with ERC-7683's `fillDeadline`/settlement assumptions is the real risk, not the contract surface.
2. **ICE internals are a black box in this vault** — intent struct, auction mechanism, settlement model undocumented; Mode B firms up only once ICE design lands.
3. **Weight/gas accounting** for permissionless solver calls through precompiles — under-recording cost is a DoS vector (flagged in [[wiki/hydration-precompiles\|hydration-precompiles]]).

## Verdict

Compatible by design; most infrastructure is already shipped. **Mode A** is a realistic near-term effort dominated by contract deployment + precompile wiring + one bridge attestation path. **Mode B** is a meaningful project gated on ICE's actual design.

## Sources

- [[wiki/ice\|ice]], [[wiki/oif\|oif]] — the two systems compared
- [[wiki/hydration-precompiles\|hydration-precompiles]] — EVM substrate, Dispatch/CallPermit/FlashLoan precompiles, ERC-20 asset wrapping
- [[wiki/pallet-otc-settlements\|pallet-otc-settlements]] — existing permissionless solver/arb pattern
- [[wiki/pallet-broadcast\|pallet-broadcast]] — `ExecutionType::Solver` / `ICE` frames, context stack
- [[wiki/route-suggester\|route-suggester]], [[wiki/smart-order-router\|smart-order-router]] — fill/route computation
- [[wiki/snowbridge\|snowbridge]], [[wiki/wormhole\|wormhole]], [[wiki/xcm\|xcm]] — cross-chain legs
