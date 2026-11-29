# silicon-bridge

![A small bridge made of circuit traces joins numeric tiles to a generic FPGA board with clean lookup cells](assets/wiki-cover.png)

*Wiki cover illustration by Codex (OpenAI).*

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/silicon-bridge?branch=main)

**Deploy spiking neural networks to FPGAs: Q8.8 fixed-point export, optional UART spike I/O, and Vivado timing-report parsing for CI gating.**

| | |
|--|--|
| **Version (main)** | 0.4.0 manifest, with commits after the published release |
| **crates.io** | [silicon-bridge 0.4.0](https://crates.io/crates/silicon-bridge/0.4.0) with Rust 1.88.0 baseline |
| **Tip (main)** | `72e2381` (#124) |
| **MSRV** | 1.88.0 for the base crate · **Development toolchain** 1.99.0 · **Edition** 2024 |
| **Features** | default: none · `uart` (`serialport` 4.3) · `nir` (`nir-rs = 0.4.5`) |
| **License** | MIT OR Apache-2.0 |
| **Repo** | https://github.com/rmems/silicon-bridge |

> [!IMPORTANT]
> - **FPGA metrics loaders (#122 / #105)** — `FpgaMetrics::load_from_project()` is **removed**. Use `load_from_impl_run(impl_dir, top_module)` (any Vivado impl run + top name) or `load_from_reports` / `load_from_path` with `impl AsRef<Path>` (Path/PathBuf, including non-UTF-8 on Linux). See [FPGA Metrics](FPGA-Metrics).
> - **Deps (#117)** — optional `nir` feature pins `nir-rs = 0.4.5` (was `=0.4.4`); still re-exported as `silicon_bridge::nir`.
> - **UART v4 codec (#96)** — new public module `fpga_codec_v4`: an opt-in, host-only frame with version byte `0x04`, a payload length, a caller-chosen `u32` request id, and a CRC-16/CCITT-FALSE trailer (`encode_request_v4` / `decode_response_v4`). **Not compatible with current Basys 3 SiliconBridge v3.0 firmware**, and `FpgaBridge` does not use it. See [UART Bridge](UART-Bridge).
> - **Ping latch recovery (#94)** — a successful `FpgaBridge::recover()` now restores the `ping` activity latch (`is_active()` back to `true`), so a failed `ping` no longer bricks the handle. Recovery still never resends.
> - **Pinned silicon-hdl v3 profile (#86) + custom contracts (#88)** — `ExportConfig::silicon_hdl_v3()` (16 in / 16 hidden / 3 classes, adds `hdl_readout_neuron_major.mem`) and `ExportContract::custom` + `ExportConfig::from_contract`. `ExportReport::profile` is now a `String`. See [Host-HDL Contract](Host-HDL-Contract) and [Parameter Export](Parameter-Export).
> - **Basys 3 UART evidence** — maintainer approval and a passing reference-board session were recorded for the 0.4.0 release. See [Release Readiness](Release-Readiness).
> - **CI** — the manifest sets the base MSRV. The optional NIR dependency has its own toolchain floor. See [CI and Quality](CI-and-Quality).

The Rust-side bridge between trained SNN parameters and FPGA hardware. You bring trained `f32` parameters (this crate does not train a network). It exports them as signed two's-complement Q8.8 `.mem` images for Vivado/Quartus `$readmemh`, provides an optional synchronous UART bridge for host↔FPGA stimulus/spike exchange, and parses Vivado timing reports for CI gating.

## Features

| Area | Capability |
|------|------------|
| Export profiles | `ExportConfig`: default **generic-dense-q88**, caller-defined `ExportContract::custom`, required-readout, pinned **silicon-hdl v3**, legacy Spikenaut-v2 |
| Checked export | `CheckedParameterExport::try_export` with typed `ParameterShapeError`; ragged rows are rejected, never silently written |
| Export traits | `FixedPointEncode`, `ParameterExport` (legacy), `MemFileWriter` (Spikenaut-v2 compatibility writer) |
| Default exporter | `FpgaParameterExporter` → signed Q8.8 `i16` + `.mem` + JSON metadata |
| Helpers | `encode_q88_signed_full`, `encode_q88_signed` (UART), `encode_q88_unsigned` (in-memory only), `q88_to_f32`, `q88_signed_to_f32`, `format_q88_hex` |
| UART codecs (no feature) | v3/dense: `DenseQ88Layout`, `encode_stimuli`, `decode_response` · v4: `encode_request_v4`, `decode_response_v4`, `crc16_ccitt_false` |
| UART transport (`uart`) | `FpgaBridge`, `SerialConfig`, explicit port/baud/timeout, `recover` / `ping` latches |
| NIR interop (`nir`) | `silicon_bridge::nir` re-export of `nir-rs` types; no HDF5 graph I/O here |
| Metrics | `FpgaMetrics`: WNS/TNS + LUT; `load_from_impl_run` / `AsRef<Path>` loaders (#122) |
| Quality | Golden Rust→HDL and UART v3/v4 contracts, property + fuzz coverage, multi-OS CI + MSRV job, coverage uploads |

## Start Here

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Install, export, UART |
| [Overview](Overview) | Wiki map |
| [Project Structure](Project-Structure) | Modules, features, `build.rs` |
| [Architecture](Architecture) | Layers and data flows (Mermaid) |
| [Q8.8 Format](Q8.8-Format) | Signed fixed-point encoding |
| [Parameter Export](Parameter-Export) | Profiles, contracts, traits, exporter |
| [Host-HDL Contract](Host-HDL-Contract) | Pinned silicon-hdl v3 profile |
| [Mem Files](Mem-Files) | Vivado `$readmemh` layout |
| [UART Bridge](UART-Bridge) | v3/dense codecs, v4 codec, transport, ports |
| [FPGA Metrics](FPGA-Metrics) | WNS/TNS/LUT parsing |
| [Boundary Matrix](Boundary-Matrix) | What this crate owns vs siblings |
| [Testing](Testing) | Golden contracts, fuzz, property |
| [CI and Quality](CI-and-Quality) | GitHub Actions, MSRV, coverage, DeepSource |
| [Release Readiness](Release-Readiness) | Publish checklist, Basys 3 hardware gate |
| [Ecosystem](Ecosystem) | Related repos |
| [Glossary](Glossary) | Terms |

## Quick export (generic path)

```rust
use silicon_bridge::FpgaParameterExporter;

let exporter = FpgaParameterExporter::from_params(
    vec![1.0, 0.5, 1.5, 0.75],           // thresholds (N)
    vec![vec![0.5; 6]; 4],               // hidden weights (N×M, row-major)
    vec![0.9; 4],                        // decay (N)
);

// Default public disk path: generic-dense-q88. No project tag, no invented
// timing, no stdout. Validates first; a ragged matrix returns an error.
let report = exporter.write_generic("fpga_output")?;
```

Runnable offline copies live in [`examples/`](https://github.com/rmems/silicon-bridge/tree/main/examples) (no FPGA, no serial device). The one exception is `uart_host_smoke`, which opens an explicit serial port with `--features uart`.

## License

Dual-licensed under MIT or Apache-2.0 at your option.

---

## Latest documentation refresh

- [Published release and newer AER export](Parameter-Export#published-release-and-newer-aer-export)
- [Devin DeepWiki](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/silicon-bridge?branch=main)
- [Repository revision reviewed](https://github.com/rmems/silicon-bridge/tree/b0cdcf8776dbe98fcb1519185edddbc4ce74fb5e)

*Wiki updates by Codex (OpenAI).*
