# Fuzzing Wickra Embed

wickra-embed parses nothing: numbers go in, numbers come out. The three
[cargo-fuzz](https://rust-fuzz.github.io/book/cargo-fuzz.html) targets decode
arbitrary bytes into a price or bar series and drive the update path with it.

## Setup

```bash
cargo install cargo-fuzz
rustup toolchain install nightly-2026-07-01   # the date the fuzz-smoke job of ci.yml pins
```

## Targets

| Target | What it exercises |
| --- | --- |
| `sma_update` | The scalar-input indicators (`Sma`, `Rsi`, `Roc`) that share the raw-f64 decode path. |
| `ema_update` | `Ema` on its own: it carries a running-average state that (unlike the windowed indicators) never resets, so it is the one most sensitive to a pathological input drifting the accumulator. |
| `ohlc_update` | The candle-input `Atr`. |

## Run

```bash
# From the repository root:
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu sma_update
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu ema_update
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu ohlc_update

# As in CI, 30 seconds each:
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu sma_update -- -max_total_time=30
```

The decoder keeps prices between 1e-6 and 1e12, the domain the indicators are
defined on. Within it a target fails on a panic, on an output that is not finite,
and on an `is_ready` that falls back to false after it was true. A panic matters
more here than elsewhere: on a microcontroller nobody catches it.
