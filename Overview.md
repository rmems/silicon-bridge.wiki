# Overview

![Wiki hero](assets/hero-16x9.jpg)

This wiki describes the published silicon-bridge 0.4.0 crate and later main-branch additions. See [Release Readiness](Release-Readiness) for their evidence and boundaries.

silicon-bridge is a host-side **deployment** layer for SNN-on-FPGA work: trained floats in, signed Q8.8 `.mem` images and a Vivado-readable manifest out. It also has an optional blocking UART bridge for live stimulus/spike exchange, a host-only integrity-bearing UART v4 codec, and a timing-report parser for CI gating. The default export path (`generic-dense-q88`) carries no project branding, no declared timing, and no stdout. Spikenaut-v2 writers, the pinned silicon-hdl v3 profile, and caller-defined contracts are explicit opt-ins.

## Page Map

| Page | Purpose |
|------|---------|
| [Home](Home) | Intro, tip table, delta since 0.3.0 |
| [Getting Started](Getting-Started) | Install and usage |
| [Project Structure](Project-Structure) | Tree, features, `build.rs` |
| [Architecture](Architecture) | Layers and Mermaid flows |
| [Q8.8 Format](Q8.8-Format) | Fixed-point |
| [Parameter Export](Parameter-Export) | Profiles / contracts / traits / exporter |
| [Host-HDL Contract](Host-HDL-Contract) | Pinned silicon-hdl v3 profile |
| [Mem Files](Mem-Files) | File outputs |
| [UART Bridge](UART-Bridge) | v3/dense + v4 codecs, transport |
| [FPGA Metrics](FPGA-Metrics) | WNS / TNS / LUT parse |
| [Boundary Matrix](Boundary-Matrix) | Owns vs siblings |
| [Testing](Testing) | Golden contracts, fuzz |
| [CI and Quality](CI-and-Quality) | CI, MSRV, coverage |
| [Release Readiness](Release-Readiness) | Publish checklist, Basys 3 gate |
| [Ecosystem](Ecosystem) | Siblings |
| [Glossary](Glossary) | Terms |

## Related

- Repo: https://github.com/rmems/silicon-bridge
- In-repo guides: [`docs/consumer.md`](https://github.com/rmems/silicon-bridge/blob/main/docs/consumer.md), [`docs/export-profiles.md`](https://github.com/rmems/silicon-bridge/blob/main/docs/export-profiles.md), [`docs/host-hdl-contract.md`](https://github.com/rmems/silicon-bridge/blob/main/docs/host-hdl-contract.md), [`docs/uart-v4-protocol.md`](https://github.com/rmems/silicon-bridge/blob/main/docs/uart-v4-protocol.md), [`docs/release-readiness.md`](https://github.com/rmems/silicon-bridge/blob/main/docs/release-readiness.md)

---
