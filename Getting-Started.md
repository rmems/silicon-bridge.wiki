# Getting Started

![Wiki hero](assets/hero-16x9.jpg)

## Install

Use the [published 0.4.0 crate](https://crates.io/crates/silicon-bridge/0.4.0) for released APIs.

```toml
[dependencies]
silicon-bridge = "0.4.0"
```

Enable `uart` for serial I/O or `nir` for NIR interop. The manifest declares Rust 1.88.0. The optional NIR dependency can require a newer compiler. To use the AER route export or newer UART readback described on the main branch, pin the [reviewed Git revision](https://github.com/rmems/silicon-bridge/tree/b0cdcf8776dbe98fcb1519185edddbc4ce74fb5e).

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
