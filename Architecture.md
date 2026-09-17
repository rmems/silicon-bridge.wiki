# Architecture

![Wiki hero](assets/hero-16x9.jpg)

## Placement

```text
trained SNN parameters (float thresholds, weights, decay — from any trainer)
              │
              ▼
      silicon-bridge   ──.mem / metadata JSON / UART frames──►  silicon-hdl (FPGA RTL)
```

Host-side **deployment** layer: encode, validate, file I/O, optional UART, timing metrics. It does not train networks and does not synthesize RTL. The default export profile (`generic-dense-q88`) is framework-agnostic: it carries no project branding, no declared timing, and no stdout.

## Layer split

| Layer | Module | Role |
|-------|--------|------|
| Export profiles | `export_profile.rs` | Named contracts: generic default, Spikenaut compatibility (`spikenaut-v2-legacy`, `spikenaut-signed-output-v1`) |
| Parameter export | `fpga_export.rs` | Checked export, Q8.8 encoders, `.mem` writers, metadata |
| UART codecs | `fpga_codec.rs` | Frame layouts + encode/decode — **`serialport`-free**, host codecs only |
| UART transport | `fpga_bridge.rs` | `serialport`-backed blocking I/O, explicit port config (`uart` feature) |
| Metrics | `fpga_metrics.rs` | Vivado timing-summary + utilization parsing for CI gates |

Codec/transport are separate crates-of-concern: you can build, fuzz, and golden-test frame codecs on any host without serial hardware.

## Owns

- Signed two's-complement Q8.8 export encoding and parameter bundles
- Vivado/Quartus `$readmemh` `.mem` generation + `parameters.json` metadata
- Named export profiles with validated filenames, overwrite policy, deterministic timestamps
- UART host frame codecs and (feature-gated) blocking transport
- Golden Rust→HDL export contracts with Icarus evidence
- WNS/TNS/LUT parsing for CI gates

## Does not own

| Area | Owner |
|------|--------|
| Neuron dynamics / training | neuromod, plasticity-lab, etc. |
| SystemVerilog / Vivado projects | **silicon-hdl** (RAM widths, UART frames, `$signed` contract) |
| Sensory encoding / MoE extract | axon-encoder, engram-parser |
| NIR interchange I/O | **nir-rs** (do not reimplement HDF5 decode here) |
| Daemon lifecycle | brainstem-daemon |

## Related

- [Boundary Matrix](Boundary-Matrix)
- [Parameter Export](Parameter-Export)
- [UART Bridge](UART-Bridge)
- [Ecosystem](Ecosystem)

---

*Last updated: September 16, 2026 · package tip `bf5b20d` (main)*
