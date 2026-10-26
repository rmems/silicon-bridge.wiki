# Getting Started

![Wiki hero](assets/hero-16x9.jpg)

## Install

**crates.io 0.3.0** is live (published 2026-09-17, built from `bf5b20d`). **`main` is the unpublished 0.3.1 candidate** with newer APIs (silicon-hdl v3 profile, custom contracts, `nir` feature, UART v4 codec, ping-latch recovery). Pick by what you need:

```toml
[dependencies]
# Registry release (no v4 codec / custom contracts / silicon_hdl_v3 / nir):
silicon-bridge = "0.3.0"

# Current main (0.3.1 candidate): git or path, as the README says for unreleased main:
# silicon-bridge = { git = "https://github.com/rmems/silicon-bridge" }
# silicon-bridge = { git = "https://github.com/rmems/silicon-bridge", rev = "<commit>" }
# silicon-bridge = { path = "../silicon-bridge" }

# Optional UART I/O (pulls in `serialport`; libudev needed on Linux to enumerate):
# silicon-bridge = { git = "https://github.com/rmems/silicon-bridge", features = ["uart"] }

# Optional NIR type interop (main only; re-exports nir-rs = 0.4.5 as silicon_bridge::nir):
# silicon-bridge = { git = "https://github.com/rmems/silicon-bridge", features = ["nir"] }
```

Needs Rust ≥ 1.99.0, enforced by a CI MSRV job. The floor was raised from 1.88.0 by explicit decision (#123); the code itself only needs 1.88.0 (edition 2024 + `if`/`let` chains), so older toolchains must stay on 0.3.0. The `nir` feature needs a newer toolchain because `nir-rs` declares a higher MSRV.

> [!NOTE]
> README, crate rustdoc (`src/lib.rs`), and `docs/consumer.md` on `main` match the registry since #124 (`72e2381`): 0.3.0 is the only crates.io version (it declares `rust-version` 1.88.0), and 0.3.1 is the unpublished candidate. `"0.3.0"` is a caret requirement, so once 0.3.1 is published it will also accept 0.3.1, which needs Rust 1.99.0; on an older toolchain pin `"=0.3.0"`. Code-level APIs on this wiki follow `main`.

## Export parameters (generic path first)

```rust
use silicon_bridge::FpgaParameterExporter;

let exporter = FpgaParameterExporter::from_params(
    vec![1.0, 0.5, 1.5, 0.75],           // thresholds (N)
    vec![vec![0.5; 6]; 4],               // hidden weights (N×M, row-major)
    vec![0.9; 4],                        // decay (N)
);

// Checked: rectangular, finite, in-range — or a typed ParameterShapeError.
// → params.thresholds / .weights / .decay_rates: Vec<i16> signed Q8.8
// → negative (Dale-inhibitory) weights survive: -1.0 → -256 → `FF00`
let params = exporter.try_export().expect("rectangular, finite, in-range");
```

Write `.mem` files — the default public disk path:

```rust
// generic-dense-q88: no project tag, no timestamp, no declared latency,
// refuse-to-overwrite unless allow_replace. Returns an ExportReport.
let report = exporter.write_generic("fpga_output")?;
assert_eq!(report.written[0], "parameters.mem");
```

That writes `parameters.mem` (thresholds), `parameters_weights.mem` (`N×M`), `parameters_decay.mem` (decay), and `parameters.json` (manifest) — ready for `$readmemh`.

Spikenaut-v2 compatibility is explicit opt-in, not the default:

```rust
use silicon_bridge::MemFileWriter;
exporter.write_mem_files("./out")?; // historical Spikenaut-v2 layout tag, wall-clock stamp, declared 35 µs
```

## UART (optional)

```bash
cargo build --features uart
```

```rust
use silicon_bridge::{FpgaBridge, SerialConfig};

// Prefer explicit config: named port, baud, finite nonzero per-I/O timeout.
let config = SerialConfig::defaults(); // 115200 baud, 100 ms
let mut bridge = FpgaBridge::open_with_config("/dev/ttyUSB0", config)?;
let response = bridge.exchange(&layout, &stimuli)?; // StimulusResponse
// After a failed exchange or ping: bridge.recover()? clears buffers and both latches (main, #94).
```

`FpgaBridge::new()` is a **legacy** probe helper (enumerates USB-serial-looking names, falls back to `/dev/ttyUSB0..2`); `process_stimuli` is the legacy pad/truncate wrapper. Port discovery is cross-platform (`ttyUSB*`/`ttyACM*` Linux, `cu.usb*`/`tty.usb*` macOS, `COM*` Windows) but any caller-selected path opens as-is.

## Consumer examples

```bash
cargo run --example generic_mem_export   # default generic-dense-q88 path (offline)
cargo run --example dense_codec          # host codec only; never opens a port
cargo run --example spikenaut_profile_export  # opt-in Spikenaut-v2 bundle + signed readout
```

All three run offline: no FPGA, no serial device, no sibling checkouts. `uart_host_smoke` (main, `--features uart`) is the exception: it opens an explicit serial port for the Basys 3 hardware gate. See [Release Readiness](Release-Readiness).

## Develop

```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
cargo test --features uart          # + serialport-backed bridge tests
cargo check --features nir          # nir re-export (newer toolchain)
cargo doc --no-deps --features uart # docs.rs-equivalent (RUSTDOCFLAGS=-D warnings)
```

## Next

- [Q8.8 Format](Q8.8-Format)
- [Parameter Export](Parameter-Export)
- [UART Bridge](UART-Bridge)
- [FPGA Metrics](FPGA-Metrics)

## Contributing

[#126](https://github.com/rmems/silicon-bridge/pull/126) (`41497d7`) added `CONTRIBUTING.md` (MSRV 1.99.0, the CI jobs including `cargo clippy --all-targets` and `cargo test --all-features --examples`, UART system packages, fuzz and coverage tooling), `SECURITY.md` (reports go through GitHub private vulnerability reporting once an admin enables it), bug and feature issue forms, a pull request template asking for a Closes/Refs link plus the Linear key, and `CODEOWNERS`.

---

*Last updated: October 26, 2026 · main tip `41497d7` (0.3.1 candidate) · Wiki Keeper (Grok Bot)*
