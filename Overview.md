# Overview

![Wiki hero](assets/hero-16x9.jpg)

Wiki map for **rmems/silicon-bridge**, grounded in package `main` @ `bf5b20d` (0.3.0, published on crates.io 2026-09-17).

silicon-bridge is a host-side **deployment** layer for SNN-on-FPGA work: trained floats in, signed Q8.8 `.mem` images and a Vivado-readable manifest out, plus an optional blocking UART bridge for live stimulus/spike exchange and a timing-report parser for CI gating. It is general-purpose: the default export path (`generic-dense-q88`) carries no project branding, no declared timing, and no stdout — Spikenaut-v2-compatible writers remain available as explicit opt-ins.

## Page Map

| Page | Purpose |
|------|---------|
| [Home](Home) | Intro |
| [Getting Started](Getting-Started) | Install and usage |
| [Project Structure](Project-Structure) | Tree |
| [Architecture](Architecture) | Stack placement |
| [Q8.8 Format](Q8.8-Format) | Fixed-point |
| [Parameter Export](Parameter-Export) | Profiles / traits / exporter |
| [Mem Files](Mem-Files) | File outputs |
| [UART Bridge](UART-Bridge) | Runtime host |
| [FPGA Metrics](FPGA-Metrics) | WNS / TNS / LUT parse |
| [Boundary Matrix](Boundary-Matrix) | Owns vs siblings |
| [Testing](Testing) | Golden contracts, fuzz |
| [CI and Quality](CI-and-Quality) | CI |
| [Ecosystem](Ecosystem) | Siblings |
| [Glossary](Glossary) | Terms |

## Related

- Repo: https://github.com/rmems/silicon-bridge
- In-repo guides: [`docs/consumer.md`](https://github.com/rmems/silicon-bridge/blob/main/docs/consumer.md), [`docs/export-profiles.md`](https://github.com/rmems/silicon-bridge/blob/main/docs/export-profiles.md), [`docs/release-readiness.md`](https://github.com/rmems/silicon-bridge/blob/main/docs/release-readiness.md)

---

*Last updated: September 16, 2026 · package tip `bf5b20d` (main)*
