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

## Crate boundaries (verified against 0.3.0)

- **Export profiles** (`export_profile.rs`) are a configuration layer on top of `CheckedParameterExport` and `Q88Encoding` — not a plugin or tensor-serialization framework. ASCII `.mem` word order is independent of UART frame byte order; there is no endianness switch for text hex.
- **UART codecs** (`fpga_codec.rs`) are `serialport`-free and do not depend on the transport; transport (`fpga_bridge.rs`) depends on codecs + `serialport`. Host codecs are **example layouts with golden-byte evidence**, not reconfiguration of FPGA firmware.
- **Metrics** (`fpga_metrics.rs`) parse report text only; they do not run synthesis.
- Only dense row-major flattening is implemented (`MatrixFlattening`); other layouts are rejected (`ExportError::UnsupportedFlattening`).

## Forbidden

- Domain product hard deps (trading/mining)
- Vendoring silicon-hdl RTL
- Full neuromod simulation pull solely to re-export dynamics
- Secrets / machine-local paths
- Reimplementing NIR HDF5 (use nir-rs later)
- Silent saturation or silent tag redefinition: checked export rejects rather than writes bad data, and the corrected signed-output profile is **not** a silent redefinition of `Spikenaut-v2`

## Sibling rules of thumb

- **neuromod** and other dynamics/trainers own dynamics; silicon-bridge takes floats after training
- **brainstem-daemon** may *use* this library; this is not a daemon
- **silicon-hdl** is the source of truth for RAM widths, the `$signed` contract, and UART frame parity — coordinate changes across repos

## Related

- [Architecture](Architecture)
- [Ecosystem](Ecosystem)

---

*Last updated: September 16, 2026 · package tip `bf5b20d` (main)*
