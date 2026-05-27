---
{"dg-publish":true,"permalink":"/wiki/oif/","title":"OIF (Open Intents Framework)","tags":["intents","cross-chain","erc-7683","standards","solvers","evm"],"dgShowBacklinks":true,"dgShowLocalGraph":true,"dgShowInlineTitle":true,"dgShowFileTree":true,"dgShowToc":true,"dg-note-properties":{"type":"concept","title":"OIF (Open Intents Framework)","tags":["intents","cross-chain","erc-7683","standards","solvers","evm"],"source_count":0,"last_updated":"2026-05-27"}}
---


# OIF (Open Intents Framework)

**TL;DR:** OIF is an open-source, EVM-centric framework + reference stack for **intent-based cross-chain execution**, anchored on the **ERC-7683** order standard. A user signs an intent (desired outcome), a permissionless **solver** fills it on the destination chain, and a settlement/attestation layer releases the user's escrowed funds to the solver. It is a neutral public good (multi-party coalition), not one protocol's product — the opposite end of the spectrum from [[wiki/hydration\|hydration]]'s vertically integrated [[wiki/ice\|ICE]].

> **Provenance:** This page is **not** backed by an ingested `raw/` source. It is written from general/model knowledge of ERC-7683 and the Open Intents Framework as of early 2026 and should be treated as a starting reference, not a verified citation. Verify against the live ERC-7683 spec and the OIF repos before relying on specifics; ingest those as a `source-*` page when available.

## What it is

- An **open standard + reference implementations** so any chain or app can support intents without building the whole stack from scratch — aimed at preventing fragmentation across competing bespoke intent systems.
- Backed by a multi-stakeholder coalition (Ethereum Foundation, Across/Risk Labs, Hyperlane, and others), positioned as a **public good** rather than a single protocol's moat.
- **EVM-first** and **liquidity-agnostic**: the framework owns no liquidity; solvers front capital and source fills wherever they can.

## ERC-7683 — the order standard

The wire format both sides agree on. Order lifecycle (origin → destination → settle):

| Step | What happens |
|------|--------------|
| **open / openFor** | User (or a relayer via permit) opens an order on the origin **InputSettler**, escrowing the input tokens. `openFor` supports gasless/sponsored opening. |
| **resolve** | Settler exposes a chain-agnostic `ResolvedCrossChainOrder` — `maxSpent`, `minReceived`, and `fillInstructions` — so any solver can reason about the order uniformly. |
| **fill** | A solver calls `fill(orderId, originData, fillerData)` on the destination **OutputSettler**, delivering the output to the user (solver fronts the funds). |
| **settle** | An oracle/attestation layer relays proof of the fill back to the origin chain, releasing the escrow to the solver. |

Key structs: `GaslessCrossChainOrder` / `OnchainCrossChainOrder` (origin-chain order), `ResolvedCrossChainOrder` (chain-agnostic view), `Output` / `FillInstruction`.

## Reference components

| Component | Role |
|-----------|------|
| **InputSettler** (origin) | Escrows user input, validates the order, releases to solver on proven fill |
| **OutputSettler** (destination) | Where the solver fills; emits the fill record consumed by settlement |
| **Oracle / settlement layer** | Cross-chain verification of fills (e.g. messaging-bridge attestation or optimistic schemes) — pluggable |
| **Reference solver** | Open-source (TypeScript) solver: discovers, validates, prices, fills, and claims orders |

The modular design means a chain plugs in by providing settler contracts + an attestation path; standard solvers then work against it with little chain-specific code.

## Relationship to Hydration / ICE

Hydration is unusually well-positioned to interoperate because the EVM substrate OIF assumes is **already present** in the runtime:

- Full Frontier EVM (chainId `222_222`), every registered asset auto-wrapped as an ERC-20, and a **Dispatch precompile** that lets an EVM contract execute native Substrate calls (i.e. an OutputSettler's `fill` can route into the [[omnipool\|omnipool]]). See [[wiki/hydration-precompiles\|hydration-precompiles]].
- Trust-minimized [[wiki/snowbridge\|snowbridge]] (Ethereum) and [[wiki/wormhole\|wormhole]] as candidate attestation/settlement paths for the cross-chain leg.
- An existing permissionless solver/arb pattern in [[wiki/pallet-otc-settlements\|pallet-otc-settlements]] (off-chain workers fill + reverse-route, gated on profit).

The full compatibility + effort assessment (two integration modes, what already exists, the hard parts) lives in **[[wiki/note-ice-oif-integration\|note-ice-oif-integration]]**.

## Why it matters

If Hydration exposes an ERC-7683-conformant settler surface, **off-the-shelf OIF solvers can route against Omnipool liquidity with near-zero Hydration-specific code** — a far lower onboarding cost than a bespoke ICE solver SDK. That makes "follow the standard to open to more solvers" the cheapest path to a competitive solver set.

## Sources

- *No ingested `raw/` source yet* — this page is general-knowledge scaffolding (see Provenance above). To back it: ingest the ERC-7683 spec and the Open Intents Framework repos/docs as a `source-*` page, then update `source_count`.
- [[wiki/ice\|ice]] — Hydration's native intent engine (the counterpart)
- [[wiki/note-ice-oif-integration\|note-ice-oif-integration]] — compatibility & effort analysis
