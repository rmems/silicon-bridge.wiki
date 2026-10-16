# Boundary Matrix

![Wiki hero](assets/hero-16x9.jpg)

Canonical doc: [`docs/boundary-matrix.md`](https://github.com/rmems/silicon-bridge/blob/main/docs/boundary-matrix.md)

## Layers (summary)

| Layer | Example |
|-------|---------|
| Core SNN dynamics | neuromod |
| Sensory / extract | axon-encoder, engram-parser |
| Topology / training | synaptic-wiring, plasticity-lab |
| Reward | limbic-critic |
| Runtime host | brainstem-daemon |
| **Deployment** | **silicon-bridge** |
| Hardware RTL | **silicon-hdl** |

## Crate boundaries (verified against main `710417f`)

- **Export profiles** (`export_profile.rs`) are a configuration layer on top of `CheckedParameterExport` and `Q88Encoding` — not a plugin or tensor-serialization framework. ASCII `.mem` word order is independent of UART frame byte order; there is no endianness switch for text hex.
- **UART codecs** (`fpga_codec.rs`, and the v4 `fpga_codec_v4.rs`) are `serialport`-free and do not depend on the transport; transport (`fpga_bridge.rs`) depends on codecs + `serialport` and drives v3/dense only. Host codecs are **example layouts with golden-byte evidence**, not reconfiguration of FPGA firmware. v4 has no matching pinned silicon-hdl firmware yet.
- **Compatibility profiles**: the silicon-hdl v3 profile pins one silicon-hdl revision (`d45163f`) and fixed dimensions; it is not a general silicon-hdl compatibility claim. Custom contracts let downstream HDL define their own ids and files without inheriting Spikenaut or silicon-hdl metadata.
- **Metrics** (`fpga_metrics.rs`) parse report text only; they do not run synthesis. Loaders take `AsRef<Path>`; `load_from_impl_run` replaces the removed Eagle-Lander `load_from_project()` (#122).
- Only dense row-major flattening is implemented (`MatrixFlattening`); other layouts are rejected (`ExportError::UnsupportedFlattening`).

## Forbidden

- Domain product hard deps (trading/mining)
- Vendoring silicon-hdl RTL
- Full neuromod simulation pull solely to re-export dynamics
- Secrets / machine-local paths
- Reimplementing NIR HDF5 (the optional `nir` feature only re-exports `nir-rs` types)
- Silent saturation or silent tag redefinition: checked export rejects rather than writes bad data, and the corrected signed-output profile is **not** a silent redefinition of `Spikenaut-v2`

## Sibling rules of thumb

- **neuromod** and other dynamics/trainers own dynamics; silicon-bridge takes floats after training
- **brainstem-daemon** may *use* this library; this is not a daemon
- **silicon-hdl** is the source of truth for RAM widths, the `$signed` contract, and UART frame parity — coordinate changes across repos

## Related

- [Architecture](Architecture)
- [Ecosystem](Ecosystem)

---

*Last updated: October 15, 2026 · main tip `710417f` (0.3.1 candidate) · Wiki Keeper (Grok Bot)*
