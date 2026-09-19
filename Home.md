# silicon-bridge

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/silicon-bridge?branch=main)

![Wiki hero](assets/hero-16x9.jpg)

**Deploy spiking neural networks to FPGAs: Q8.8 fixed-point export, optional UART spike I/O, and Vivado timing-report parsing for CI gating.**

**Version:** 0.3.0 (published [crates.io](https://crates.io/crates/silicon-bridge), 2026-09-17) | **Edition:** 2024 | **rust-version:** 1.88.0 | **License:** MIT OR Apache-2.0

The Rust-side bridge between trained SNN parameters and FPGA hardware. Bring your own trained `f32` parameters — this crate does not train a network — and it exports them as signed two's-complement Q8.8 `.mem` images for Vivado/Quartus `$readmemh`, provides an optional synchronous UART bridge for host↔FPGA stimulus/spike exchange, and parses Vivado timing reports for CI gating. It is a general-purpose deployment layer for any SNN-to-FPGA workflow.

## Features

| Area | Capability |
|------|------------|
| Export profiles | `ExportConfig` — default **generic-dense-q88** path (framework-agnostic); opt-in Spikenaut compatibility profiles |
| Checked export | `CheckedParameterExport::try_export` with typed `ParameterShapeError`; ragged rows rejected, never silently written |
| Export traits | `FixedPointEncode`, `ParameterExport` (legacy), `MemFileWriter` (Spikenaut-v2 compatibility writer) |
| Default exporter | `FpgaParameterExporter` → signed Q8.8 `i16` + `.mem` + JSON metadata |
| Helpers | `encode_q88_signed_full`, `encode_q88_signed` (UART), `encode_q88_unsigned` (in-memory only), `q88_to_f32`, `q88_signed_to_f32`, `format_q88_hex` |
| UART (`uart` feature) | Codecs (`DenseQ88Layout`, `encode_stimuli`, `decode_response`) split from transport (`FpgaBridge`, `SerialConfig`, explicit baud/timeout) |
| Metrics | `FpgaMetrics` — WNS and TNS from Vivado timing summaries, LUT utilization from `report_utilization` |
| Quality | Golden Rust→HDL contracts with Icarus evidence, property + fuzz coverage, multi-OS CI |

## Start Here

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Install, export, UART |
| [Overview](Overview) | Wiki map |
| [Project Structure](Project-Structure) | Modules and features |
| [Architecture](Architecture) | Placement in the stack |
| [Q8.8 Format](Q8.8-Format) | Signed fixed-point encoding |
| [Parameter Export](Parameter-Export) | Profiles, traits, exporter |
| [Mem Files](Mem-Files) | Vivado `$readmemh` layout |
| [UART Bridge](UART-Bridge) | Codecs, transport, ports |
| [FPGA Metrics](FPGA-Metrics) | WNS/TNS/LUT parsing |
| [Boundary Matrix](Boundary-Matrix) | Owns vs siblings |
| [Testing](Testing) | Golden contracts, fuzz, property |
| [CI and Quality](CI-and-Quality) | GitHub Actions, DeepSource |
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

// Default public disk path: generic-dense-q88 — no project tag, no invented
// timing, no stdout. Validates first; a ragged matrix returns an error.
let report = exporter.write_generic("fpga_output")?;
```

Runnable offline copies live in [`examples/`](https://github.com/rmems/silicon-bridge/tree/main/examples) (no FPGA, no serial device).

## License

Dual-licensed under MIT or Apache-2.0 at your option.

---

*Last updated: September 17, 2026 · package tip `bf5b20d` (main) · 0.3.0 published on crates.io*
