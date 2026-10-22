# Ecosystem

![Wiki hero](assets/hero-16x9.jpg)

| Repo | Role |
|------|------|
| **silicon-bridge** (this) | Host Q8.8 export, UART v3/v4 codecs + transport, WNS/TNS/LUT metrics |
| **[silicon-hdl](https://github.com/rmems/silicon-hdl)** | SystemVerilog core / `WeightRam` / signed-RAM contract; golden-contract partner (vendored `WeightRam` at `d45163f` for Icarus evidence) |
| **[nir-rs](https://github.com/Limen-Neural/nir-rs)** | NIR IR; **optional** dependency behind the `nir` feature (`=0.4.5`, re-exported as `silicon_bridge::nir`). No HDF5 decode is reimplemented here |
| **[neuromod](https://github.com/Limen-Neural/neuromod)** | SNN dynamics (trains/produces the floats this crate exports) |
| **[SynapticDistill.jl](https://github.com/rmems/SynapticDistill.jl)** | Julia training + distillation (Q8.8 export path), listed in the README |
| **brainstem-daemon** | Headless runtime host (may *use* this library; this crate is not a daemon) |
| **limbic-critic** | Reward modulators |
| **axon-encoder** / **engram-parser** | Sensory / MoE extract |

All repo links point at the current owner (`rmems` / `Limen-Neural` post-transfer). Prefer **silicon-hdl** over legacy "Spikenaut-Hardware" naming in new docs.

## Related

- [Architecture](Architecture)
- [Boundary Matrix](Boundary-Matrix)

---

*Last updated: October 22, 2026 · main tip `72e2381` (0.3.1 candidate) · Wiki Keeper (Grok Bot)*
