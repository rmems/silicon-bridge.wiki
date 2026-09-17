# Parameter Export

![Wiki hero](assets/hero-16x9.jpg)

`src/fpga_export.rs` + `src/export_profile.rs`

## Export profiles (generic first)

Generic export profiles are separated from project defaults. Three named contracts share one checked validator and the per-block encoding policy:

| Profile | Identity (`ExportProfile::id`) | Schema | Readout | Timestamp | `target_latency_us` | Overwrite |
|---|---|---|---|---|---|---|
| **Generic dense Q8.8** (default) | `generic-dense-q88` | `silicon-bridge-dense-q88-v1` | optional | omitted unless supplied | omitted unless declared | refuse unless `allow_replace` |
| Required readout | `spikenaut-signed-output-v1` | `spikenaut-signed-output-v1` | **required** `K×N` | omitted unless supplied | omitted unless declared | refuse unless `allow_replace` |
| Legacy Spikenaut-v2 | `spikenaut-v2-legacy` | `Spikenaut-v2` (historical tag) | optional | wall-clock RFC 3339 | declared `35.0` (not measured) | replace (historical) |

Start here — `ExportConfig::default()` **is** `ExportConfig::generic()`:

```rust
use silicon_bridge::{ExportConfig, FpgaParameterExporter};

let exporter = FpgaParameterExporter::from_params(
    vec![1.0, 0.5, 1.5, 0.75],
    vec![vec![0.5; 6]; 4],
    vec![0.9; 4],
);

// Default public path: writes the generic-dense-q88 bundle.
let report = exporter
    .write_with_config("out", &ExportConfig::generic())?;
// Equivalent shortcut:
let report = exporter.write_generic("out")?;
```

- **Required signed `K×N` readout:** `ExportConfig::generic_with_required_readout()` — missing readout is `ExportError::MissingRequiredReadout`. The Spikenaut-named alias `ExportConfig::spikenaut_signed_output_v1()` writes the same on-disk profile id (`spikenaut-signed-output-v1`), **not** a silent redefinition of `Spikenaut-v2`.
- **Legacy Spikenaut-v2** (existing tooling that keys on the `"Spikenaut-v2"` tag, documented filenames, overwrite-in-place, declared 35 µs target): `ExportConfig::legacy_spikenaut_v2()` / `MemFileWriter::write_mem_files`. A compatibility default, not the recommended path.

Schema version, producer crate / crate version, and profile / model identity are separate `FpgaMetadata` fields. Matching `parameters.mem` / `parameters_weights.mem` filenames does **not** imply silicon-hdl compatibility.

## Checked export with typed errors

```rust
use silicon_bridge::{CheckedParameterExport, FpgaParameterExporter};

let exporter = FpgaParameterExporter::from_params(thresholds, weights, decay);
exporter.validate()?;                    // Result<(), ParameterShapeError>
let params = exporter.try_export()?;     // checked bundle: Vec<i16> signed Q8.8
let (params, report) = exporter.try_export_with_report()?; // SaturationReport when clamping
```

| Error | When |
|-------|------|
| `ParameterShapeError::EmptyLayer` | No neurons at all |
| `ParameterShapeError::EmptyBlock { block }` | A required block is empty |
| `ParameterShapeError::RaggedWeights { expected, row, len }` | Weight rows disagree in length — **rejected, never written** |
| `ParameterShapeError::RaggedReadout { expected, row, len }` | Optional readout rows disagree |
| `ParameterShapeError::DimensionMismatch { block, expected, actual }` | Thresholds / weights / decay disagree with `N` |
| `ParameterShapeError::ReadoutShape { .. }` | Readout is not `K×N` |
| non-finite / out-of-range values | Rejected under default `RangePolicy::Reject`; `RangePolicy::Saturate` clamps and records every clamp in a `SaturationReport`, and only `try_export_with_report` applies it — `try_export` and `write_mem_files` return `ParameterShapeError::SaturationRequiresReport` so a clamp list cannot be silently dropped |

`MemFileWriter::write_mem_files` validates **before** touching the filesystem, so a ragged matrix returns an error instead of writing `.mem` files that load misaligned into `WeightRam`. Writes stage the complete bundle under `.silicon-bridge-staging-*` in `output_dir` before promoting files into place.

## Traits

| Trait | Method | Role |
|-------|--------|------|
| `FixedPointEncode` | `encode_q88(f32) -> i16` | Single-value encode (**breaking change**: was `u16`, now `i16`) |
| `ParameterExport` | `export() -> FpgaParameters` | Full bundle, infallible — **legacy** (still flattens ragged matrices and saturates); prefer `try_export` for images that will be synthesized |
| `CheckedParameterExport` | `try_export() -> Result<FpgaParameters, ParameterShapeError>` | Validated bundle, typed errors |
| `MemFileWriter` | `write_mem_files(dir) -> Result<ExportReport, Self::Error>` | Disk layout; legacy default stamps the Spikenaut-v2 path |

## `FpgaMetadata` highlights

`version` (`EXPORT_FORMAT_VERSION` = `"Spikenaut-v2"` historical tag), `timestamp` (RFC 3339 UTC — generic path omits), `num_neurons` / `num_channels`, optional `target_latency_us` (declared, never measured), `memory_usage_kb`, `encodings` (`BlockEncodings` per-block signedness), `profile`, `schema_version`, `producer_crate` (`"silicon-bridge"`), `producer_version`, `model_id`, `flattening` (`MatrixFlattening`; only dense row-major is implemented). Deterministic when `TimestampPolicy::Omit` / `Supplied` — same input and config yield byte-identical JSON.

## Related

- [Mem Files](Mem-Files)
- [Q8.8 Format](Q8.8-Format)
- [Testing](Testing) (golden contracts)

---

*Last updated: September 16, 2026 · package tip `bf5b20d` (main)*
