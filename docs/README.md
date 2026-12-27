# Documentation

wickra-embed makes three promises: no allocator, the same bits as `wickra-core`,
and a bound on the slowest update. Each has its page here:

| Page | The promise, and how it is kept |
|------|---------------------------------|
| [NO_STD.md](NO_STD.md) | `#![no_std]` and no `alloc`: the feature switch, the `libm` math, the panic-free update path, the targets |
| [PARITY.md](PARITY.md) | Bit equality with `wickra-core`, the test behind it, and the one rule for contributors |
| [LATENCY.md](LATENCY.md) | Why an update is bounded, and the rolling-sum reseed that is its worst case |
| [INDICATORS.md](INDICATORS.md) | The five indicators of v0.1, the `Indicator` contract, how to add a sixth |
| [C_ABI.md](C_ABI.md) | Caller-allocated handles, size and alignment at runtime, return codes |

[`ARCHITECTURE.md`](../ARCHITECTURE.md), one level up, shows how the crates fit
together.

## Editing the docs

Whoever ports an indicator edits `INDICATORS.md` in the same pull request; the
parity test and the page name the same operations in the same order. The pages of
[embed.wickra.org](https://embed.wickra.org) come from another repository,
[wickra-embed-site](https://github.com/wickra-lib/wickra-embed-site) (VitePress).
