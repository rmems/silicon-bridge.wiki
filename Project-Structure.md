# Project Structure

![Wiki hero](assets/hero-16x9.jpg)

```text
silicon-bridge/
├── src/
│   ├── lib.rs              # re-exports; #![forbid(unsafe_code)]
│   ├── export_profile.rs   # ExportProfile / ExportConfig / ExportFileLayout / ExportReport
│   ├── fpga_export.rs      # Q8.8 encoders, traits, FpgaParameterExporter, MemFileWriter
│   ├── fpga_codec.rs       # UART codecs (serialport-free): DenseQ88Layout, frames
│   ├── fpga_bridge.rs      # UART transport behind `uart` feature (serialport)
│   └── fpga_metrics.rs     # Vivado WNS/TNS/LUT parsing
├── docs/
│   ├── boundary-matrix.md
│   ├── consumer.md             # independent-consumer guide (ships in the crate package)
│   ├── export-profiles.md      # profile migration note (ships in the crate package)
│   ├── release-readiness.md
│   ├── tech-debt-register.md
│   └── logo.png                # excluded from the crates.io tarball
├── examples/
│   ├── README.md
│   ├── generic_mem_export.rs   # default generic-dense-q88 path
│   ├── dense_codec.rs          # host codec only, no port
│   └── spikenaut_profile_export.rs  # opt-in Spikenaut-v2 + signed readout
├── tests/
│   ├── golden/                 # committed golden fixtures
│   │   ├── golden_export_contract.rs … # hand-specified Rust→HDL contracts
│   │   ├── hdl/run.sh          # optional Icarus simulation evidence
│   │   └── uart/               # independent binary golden frames
│   └── …
├── fuzz/fuzz_targets/         # chunked_frames, decode_response, encode_stimuli, q88_codecs
├── .github/workflows/
│   ├── ci.yml                  # fmt, multi-OS test, uart job, fuzz build
│   └── project-hardware.yml    # issue sync to the rmems Hardware project board
├── Cargo.toml
└── AGENTS.md / REVIEW.md
```

## Features

| Feature | Default | Effect |
|---------|---------|--------|
| *(none)* | yes | Export profiles, Q8.8 codecs, metrics |
| `uart` | off | `FpgaBridge`, `find_fpga_ports`, `list_serial_ports` via `serialport` |

## Dependencies

| Crate | Role |
|-------|------|
| `serde` / `serde_json` | Parameter metadata JSON |
| `chrono` | Export timestamps (legacy Spikenaut-v2 path) |
| `serialport` (opt) | UART transport only |
| `tempfile`, `sha2`, `proptest` (dev) | Tests |

No domain or simulation stacks. No unsafe code (`#![forbid(unsafe_code)]`).

## Cargo profiles

Four named profiles: `dev` (fast iteration), `test` (slightly optimized, inherits dev), `release` (`opt-level 3`, LTO, single codegen unit), `bench` (mirrors release with debug symbols for profiler symbolization).

## Related

- [Architecture](Architecture)
- [CI and Quality](CI-and-Quality)

---

*Last updated: September 16, 2026 · package tip `bf5b20d` (main)*
