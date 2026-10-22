# Mem Files

![Wiki hero](assets/hero-16x9.jpg)

Produced by `ExportConfig`-driven writers (`write_generic` / `write_with_config` / `MemFileWriter::write_mem_files`). Contracts choose the basenames; the table shows the defaults.

| File | Content |
|------|---------|
| `parameters.mem` | Threshold vector (`N` words), one uppercase 16-bit hex word per line (`{:04X}`) |
| `parameters_weights.mem` | Hidden weights, flattened `N×M` row-major |
| `parameters_decay.mem` | Decay rates (`N` words) |
| `parameters_output_weights.mem` | Signed class-major `K×N` readout (when supplied; required by the required-readout and silicon-hdl v3 profiles) |
| `hdl_readout_neuron_major.mem` | **silicon-hdl v3 profile only** (`main`): the same readout transposed to neuron-major `N×K` for silicon-hdl `OutputLayer`. See [Host-HDL Contract](Host-HDL-Contract) |
| `parameters.json` | Metadata manifest: `FpgaMetadata` + per-block signedness (`encodings`) |

Filenames come from `ExportFileLayout` (`spikenaut_deployment()` / `generic_default()` describe the same practical basenames — descriptive, not branded) and are a small validated layout: unique single-component relative basenames, no absolute paths, no `..` traversal (violations are `ExportError::UnsafeFilename` / `DuplicateFilename`). ASCII `.mem` word order is independent of UART frame byte order; there is no endianness switch for text hex.

## Signed two's-complement words

Every word is **signed two's-complement Q8.8** (`encode_q88_signed_full`): `-1.0` lands on disk as `FF00`, not `0000`. This matches the silicon-hdl RAM signedness contract. See [Q8.8 Format](Q8.8-Format) and the #60 fix notes.

## Metadata JSON

`parameters.json` serializes the validated `FpgaParameters`: `version`, `timestamp` (omitted on the generic path), `num_neurons`, `num_channels`, optional `target_latency_us` (declared, never measured), `memory_usage_kb` (`(n_params × 2) / 1024`), per-block `encodings`, `profile`, `schema_version`, `producer_crate`, `producer_version`, `model_id`, `flattening`, `rounding`, `overflow_policy`, `q_format`, `readout_shape`, `blocks`, and (silicon-hdl v3 only) `compatibility`. Deterministic on the generic path — no stdout summary printed.

## Related

- [Parameter Export](Parameter-Export)
- [Host-HDL Contract](Host-HDL-Contract)
- [Q8.8 Format](Q8.8-Format)
- [Testing](Testing)

---

*Last updated: October 22, 2026 · main tip `72e2381` (0.3.1 candidate) · Wiki Keeper (Grok Bot)*
