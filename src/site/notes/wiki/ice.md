---
{"dg-publish":true,"permalink":"/wiki/ice/","title":"ICE (Intent Composing Engine)","tags":["trading","intents","cross-chain","upcoming"],"dgShowBacklinks":true,"dgShowLocalGraph":true,"dgShowInlineTitle":true,"dgShowFileTree":true,"dgShowToc":true,"dg-note-properties":{"type":"concept","title":"ICE (Intent Composing Engine)","tags":["trading","intents","cross-chain","upcoming"],"source_count":1,"last_updated":"2026-05-27"}}
---


# ICE (Intent Composing Engine)

**TL;DR:** ICE (Intent Composing Engine) is [[wiki/hydration\|hydration]]'s upcoming intent-based trading model where users express desired outcomes and the protocol finds optimal execution paths, extended to cross-chain trading via [[wiki/xcm\|xcm]] and bridges ([[wiki/snowbridge\|snowbridge]], [[wiki/wormhole\|wormhole]]). It is the vertically integrated, runtime-level counterpart to the external [[wiki/oif\|OIF / ERC-7683]] standard.

## Status

ICE is in development and not yet live as of the last source update (September 2025).

## Intent model

Users declare a desired outcome (the intent) rather than a specific execution path; the protocol/solvers determine how to fill it, composing across Hydration's native venues ([[omnipool\|omnipool]], [[wiki/stableswap\|stableswap]], [[wiki/xyk-pools\|XYK]]) and, where needed, cross-chain legs. Because Hydration is an appchain, ICE executes at the **Substrate runtime level** rather than as smart contracts — the same property that lets an Omnipool LP position back a [[wiki/hydration-borrow\|borrow]] also lets ICE compose intents against protocol liquidity natively.

## Execution accounting

The trade-event plumbing already anticipates ICE and solver-driven fills. The shared [[wiki/pallet-broadcast\|pallet-broadcast]] `ExecutionType` enum reserves dedicated frames:

```rust
// pallets/broadcast/src/types.rs
pub enum ExecutionType {
    Omnipool(u32), Stableswap(u32), XYK(u32), LBP(u32), OTC(u32),
    Router(u32), DCA(u32), HSM(u32), Batch(u32), Solver(u32), ICE(u32),
}
```

These frames are pushed/popped around nested inner trades (stack bound `MAX_STACK_SIZE = 16`) so a single intent's composed execution emits a coherent `Swapped3` event trail. The presence of a distinct `Solver` frame alongside `ICE` signals the design accounts for solver-driven execution as a first-class path.

## Cross-chain

ICE's cross-chain reach uses [[wiki/xcm\|xcm]] for Polkadot-native legs and [[wiki/snowbridge\|snowbridge]] / [[wiki/wormhole\|wormhole]] for connections beyond Polkadot (Ethereum, and the broader set the XC stack supports).

## Relationship to OIF / ERC-7683

ICE and the [[wiki/oif\|Open Intents Framework]] are the same idea at opposite ends of a spectrum: ICE is a single-chain, vertically integrated *engine* that wins on native liquidity composition; OIF is a chain-neutral *standard + reference stack* for many protocols. They are complementary rather than competing — Hydration could expose an ERC-7683 settler surface so external OIF solvers fill against the Omnipool. Full compatibility and effort analysis: [[wiki/note-ice-oif-integration\|note-ice-oif-integration]].

## Not yet documented in this vault

The following ICE internals are **not** captured here because they are not in an ingested source: the concrete intent struct, the solver selection/auction mechanism (on-chain auction vs. off-chain competition), and the settlement model. Update this page once ICE design docs or code land.

## Sources

- [[wiki/source-hydration-general-context\|source-hydration-general-context]]
- [[wiki/pallet-broadcast\|pallet-broadcast]] — `ExecutionType::ICE` / `Solver` frames
- [[wiki/oif\|oif]], [[wiki/note-ice-oif-integration\|note-ice-oif-integration]] — standard counterpart & integration analysis
