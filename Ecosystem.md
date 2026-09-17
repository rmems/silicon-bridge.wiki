# Ecosystem

![Wiki hero](assets/hero-16x9.jpg)

| Repo | Role |
|------|------|
| **silicon-bridge** (this) | Host Q8.8 export, UART codecs/transport, WNS/TNS/LUT metrics |
| **[silicon-hdl](https://github.com/rmems/silicon-hdl)** | SystemVerilog core / `WeightRam` / signed-RAM contract; golden-contract partner (vendored `WeightRam` at `d45163f` for Icarus evidence) |
| **[nir-rs](https://github.com/Limen-Neural/nir-rs)** | NIR IR (future consumer, not a dependency — do not reimplement HDF5 decode here) |
| **neuromod** | SNN dynamics (trains/produces the floats this crate exports) |
| **brainstem-daemon** | Headless runtime host (may *use* this library; this crate is not a daemon) |
| **limbic-critic** | Reward modulators |
| **axon-encoder** / **engram-parser** | Sensory / MoE extract |

All repo links point at the current owner (`rmems` / `Limen-Neural` post-transfer). Prefer **silicon-hdl** over legacy "Spikenaut-Hardware" naming in new docs.

## Related

- [Architecture](Architecture)
- [Boundary Matrix](Boundary-Matrix)

---

*Last updated: September 16, 2026 · package tip `bf5b20d` (main)*
