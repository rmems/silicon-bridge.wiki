# Ecosystem

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

| Repo | Role |
|------|------|
| **silicon-bridge** (this) | Host Q8.8 export, UART, WNS metrics |
| **[silicon-hdl](https://github.com/Limen-Neural/silicon-hdl)** | SystemVerilog core / WeightRam / NeuronParamRam / Basys3 |
| **[nir-rs](https://github.com/Limen-Neural/nir-rs)** | NIR IR (future consumer, not dep yet) |
| **neuromod** | SNN dynamics |
| **brainstem-daemon** | Headless runtime host |
| **limbic-critic** | Reward modulators |
| **SynapticDistill.jl** | Julia training / distillation (related Q8.8 path) |
| **axon-encoder** / **engram-parser** | Sensory / MoE extract |

Prefer **silicon-hdl** over legacy “Spikenaut-Hardware” naming in new docs.

## Related

- [Architecture](Architecture)
- [Boundary Matrix](Boundary-Matrix)

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `de069cd` (main)*
