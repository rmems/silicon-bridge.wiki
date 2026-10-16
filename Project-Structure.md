# Project Structure

![Wiki hero](assets/hero-16x9.jpg)

```text
silicon-bridge/
├── build.rs                # captures SILICON_BRIDGE_GIT_REV for profiled export metadata
├── src/
│   ├── lib.rs              # re-exports; #![forbid(unsafe_code)], #![deny(missing_docs)]; `nir` re-export
│   ├── fpga_export.rs      # Q8.8 encoders, traits, FpgaParameterExporter, MemFileWriter
│   ├── export_profile.rs   # ExportProfile / ExportContract / ExportConfig / CompatibilityMetadata
│   │                       #   (private submodule of fpga_export via #[path])
│   ├── fpga_codec.rs       # UART v3/dense codecs (serialport-free): DenseQ88Layout, frames
│   ├── fpga_codec_v4.rs    # UART v4 framed codec + CRC-16/CCITT-FALSE (pub mod, serialport-free)
│   ├── fpga_bridge.rs      # UART transport behind `uart` feature (serialport)
│   └── fpga_metrics.rs     # Vivado WNS/TNS/LUT parsing
├── docs/
│   ├── boundary-matrix.md
│   ├── consumer.md             # independent-consumer guide        (ships in package)
│   ├── export-profiles.md      # profile migration note            (ships)
│   ├── host-hdl-contract.md    # pinned silicon-hdl v3 contract    (ships)
│   ├── uart-v4-protocol.md     # UART v4 host contract             (ships)
│   ├── hardware-smoke-note.md  # Basys 3 UART session template     (ships; not yet recorded)
│   ├── release-readiness.md    # publish checklist incl. §5 gate   (ships)
│   ├── tech-debt-register.md
│   └── logo.png                # excluded from the crates.io tarball
├── examples/
│   ├── README.md
│   ├── generic_mem_export.rs        # default generic-dense-q88 path
│   ├── dense_codec.rs               # host codec only, no port
│   ├── spikenaut_profile_export.rs  # opt-in Spikenaut-v2 + signed readout
│   └── uart_host_smoke.rs           # live UART, `--features uart`, explicit port only
├── scripts/
│   ├── smoke-packaged-consumer.sh   # out-of-tree build against `cargo package`
│   └── smoke-hardware-uart.sh       # maintainer Basys 3 host session (#84)
├── tests/
│   ├── golden_export_contract.rs / golden_uart_contract.rs / golden_uart_v4_contract.rs
│   ├── codec_properties.rs / q88_properties.rs / fuzz_regressions.rs / consumer_examples.rs
│   └── golden/                 # generic_4x6, spikenaut_16, uart (+ uart/v4), hdl (Icarus)
├── fuzz/fuzz_targets/          # chunked_frames, decode_response, encode_stimuli, q88_codecs
├── .github/workflows/
│   ├── ci.yml                  # msrv 1.88.0, fmt, multi-OS test, uart, fuzz build
│   ├── quality.yml             # LCOV → Codecov / Qlty / Codacy
│   └── project-hardware.yml    # issue sync to the rmems Hardware project board
├── .kiro/specs/hardware-publish-gate/  # design/requirements/tasks behind #95
├── .codecov.yml · .codacy.yml · .deepsource.toml · .coderabbit.yaml
├── .agents/setup               # Amp orb setup script (repo tooling)
├── Cargo.toml
└── AGENTS.md / CLAUDE.md / REVIEW.md
```

## Features

| Feature | Default | Effect |
|---------|---------|--------|
| *(none)* | yes | Export profiles/contracts, Q8.8 codecs, UART v3/dense + v4 codecs, metrics |
| `uart` | off | `FpgaBridge`, `SerialConfig`, `find_fpga_ports`, `list_serial_ports` via `serialport` |
| `nir` | off | `pub use nir_rs as nir` (`nir-rs = 0.4.5`, `default-features = false`); type surface only, no HDF5 I/O; higher MSRV than the crate |

## Dependencies

| Crate | Role |
|-------|------|
| `serde` / `serde_json` | Parameter metadata JSON |
| `chrono` | Export timestamps (legacy Spikenaut-v2 path) |
| `serialport` 4.3 (opt) | UART transport only |
| `nir-rs` `=0.4.5` (opt) | NIR type interop (`nir` feature) |
| `tempfile` 3.10, `sha2` 0.11, `proptest` 1.7 (dev) | Tests |

No domain or simulation stacks. No unsafe code.

## `build.rs`

Runs `git rev-parse HEAD` in the crate checkout and sets `SILICON_BRIDGE_GIT_REV` (a 40-hex SHA, or `unknown` when there is no `.git`, e.g. a packaged build). It watches `HEAD`, the current ref, and `packed-refs` (worktree-aware) so the value tracks commits. The silicon-hdl v3 profile writes it to `metadata.compatibility.silicon_bridge_revision`.

## Cargo profiles

Four named profiles: `dev` (fast iteration), `test` (`opt-level 1`, inherits dev), `release` (`opt-level 3`, LTO, single codegen unit), `bench` (mirrors release with debug symbols).

## Related

- [Architecture](Architecture)
- [CI and Quality](CI-and-Quality)

---

*Last updated: October 15, 2026 · main tip `710417f` (0.3.1 candidate) · Wiki Keeper (Grok Bot)*
