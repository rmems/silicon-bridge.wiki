# Mem Files

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Produced by `MemFileWriter::write_mem_files` / `export_to_mem_files`.

| File | Content |
|------|---------|
| `parameters.mem` | Thresholds, one hex word per line (`{:04X}`) |
| `parameters_weights.mem` | Flattened Q8.8 weights |
| `parameters_decay.mem` | Decay rates |
| `parameters.json` | Pretty-printed `FpgaParameters` (serde) |

Ready for Vivado/Quartus `$readmemh` into silicon-hdl RAMs.

Console summary prints counts, version, memory estimate, and paths.

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `de069cd` (main)*
