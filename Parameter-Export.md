# Parameter Export

![Wiki hero](assets/hero-16x9.jpg)

`src/fpga_export.rs` + `src/export_profile.rs`

## Export profiles and contracts (generic first)

Every profile is an `ExportContract` selected through `ExportConfig`. All share one checked validator and the per-block encoding policy. Predefined contracts plus a caller-defined custom contract (new on `main`, #88):

| Profile | Identity | Schema | Readout | Timestamp | `target_latency_us` | Overwrite |
|---|---|---|---|---|---|---|
| **Generic dense Q8.8** (default) | `generic-dense-q88` | `silicon-bridge-dense-q88-v1` | optional | omitted unless supplied | omitted unless declared | refuse unless `allow_replace` |
| Custom contract (`main`) | caller-supplied | caller-supplied | `ReadoutContract`: optional, required `K×N`, or required `K×N` + HDL-native `N×K` | omitted unless supplied | omitted unless declared | refuse unless `allow_replace` |
| Required readout | `spikenaut-signed-output-v1` | `spikenaut-signed-output-v1` | **required** `K×N` | omitted unless supplied | omitted unless declared | refuse unless `allow_replace` |
| silicon-hdl v3 reference (`main`) | `silicon-hdl-v3-compatible` | `silicon-hdl-v3-profile-v2` | **required** `K×N` + `hdl_readout_neuron_major.mem` (`N×K`) | omitted unless supplied | omitted unless declared | refuse unless `allow_replace` |
| Legacy Spikenaut-v2 | `spikenaut-v2-legacy` | `Spikenaut-v2` (historical tag) | optional | wall-clock RFC 3339 | declared `35.0` (not measured) | replace (historical) |

Start here: `ExportConfig::default()` **is** `ExportConfig::generic()`:

```rust
use silicon_bridge::{ExportConfig, FpgaParameterExporter};

let exporter = FpgaParameterExporter::from_params(
    vec![1.0, 0.5, 1.5, 0.75],
    vec![vec![0.5; 6]; 4],
    vec![0.9; 4],
);

// Default public path: writes the generic-dense-q88 bundle.
let report = exporter.write_with_config("out", &ExportConfig::generic())?;
// Equivalent shortcut:
let report = exporter.write_generic("out")?;
```

- **Custom HDL / board contract** (`main`): `ExportContract::custom(profile_id, schema_version, ExportFileLayout, ReadoutContract)` → `ExportConfig::from_contract(contract)`. Writes the same dense Q8.8 format without Spikenaut branding or silicon-hdl compatibility metadata. Blank ids → `ExportError::EmptyContractIdentifier`; a required readout without a readout filename → `ExportError::MissingReadoutFilename`. A custom contract keeps non-overwriting defaults even if its id matches a predefined legacy profile.
- **Required signed `K×N` readout:** `ExportConfig::generic_with_required_readout()`. A missing readout is `ExportError::MissingRequiredReadout`. The Spikenaut-named alias `ExportConfig::spikenaut_signed_output_v1()` writes the same on-disk profile id. It is **not** a silent redefinition of `Spikenaut-v2`.
- **Pinned silicon-hdl v3** (`main`): `ExportConfig::silicon_hdl_v3()`. Exactly 16 in / 16 hidden / 3 classes, immutable file layout, records `metadata.compatibility`. See [Host-HDL Contract](Host-HDL-Contract).
- **Legacy Spikenaut-v2** (tooling that keys on the `"Spikenaut-v2"` tag, documented filenames, overwrite-in-place, declared 35 µs target): `ExportConfig::legacy_spikenaut_v2()` / `MemFileWriter::write_mem_files`. A compatibility default, not the recommended path.

`ExportConfig` builders: `with_files` (refused on immutable layouts), `allow_replace`, `prohibit_overwrite`, `without_timestamp`, `with_timestamp`, `with_declared_target_latency_us`, `with_model_id`.

> [!WARNING]
> **Breaking on `main` (vs 0.3.0):** `ExportReport::profile` is now a `String` and `ExportConfig::profile()` returns `&str`. `ExportError::ImmutableFileLayout`, `MissingRequiredReadout`, and `UnsupportedCompatibilityShape` carry `String` profile ids; callers building them from literals need `.into()` / `.to_owned()`.

Schema version, producer crate / crate version, and profile / model identity are separate `FpgaMetadata` fields. Matching `parameters.mem` / `parameters_weights.mem` filenames does **not** imply silicon-hdl compatibility; the silicon-hdl v3 profile is the explicit path for that.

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

`version` (`EXPORT_FORMAT_VERSION` = `"Spikenaut-v2"` historical tag; empty on the generic path), `timestamp` (RFC 3339 UTC; generic path omits), `num_neurons` / `num_channels`, optional `target_latency_us` (declared, never measured), `memory_usage_kb`, `encodings` (`BlockEncodings` per-block signedness), `profile`, `schema_version`, `producer_crate` (`"silicon-bridge"`), `producer_version`, `model_id`, `flattening` (`MatrixFlattening`; only dense row-major is implemented), `rounding`, `overflow_policy`, `q_format`, `readout_shape`, `blocks`, and `compatibility` (`CompatibilityMetadata`, only set by the silicon-hdl v3 profile). Deterministic when `TimestampPolicy::Omit` / `Supplied`: same input and config yield byte-identical JSON.

`ExportReport`: `profile` (`String`), `output_dir`, `written` (basenames in write order), `overwrite`, `num_neurons`, `num_channels`, `readout_shape`.

## Related

- [Mem Files](Mem-Files)
- [Q8.8 Format](Q8.8-Format)
- [Host-HDL Contract](Host-HDL-Contract)
- [Testing](Testing) (golden contracts)

---

## Published release and newer AER export

The published crate is `silicon-bridge` 0.4.0 and declares Rust 1.88.0. The repository's 0.4.0 manifest also includes newer work beyond the release tag: the `aer-route-v1` profile emits a sixteen-entry routing image and records per-file SHA-256 hashes with the profile metadata. NIR export can derive canonical input-order routing or accept an explicit hardware plan. The host side adds `0xA6` RAM readback and a recorded telemetry-log replay example. Use the versioned docs for released APIs and the pinned main source for later additions.

[docs/consumer.md](https://github.com/rmems/silicon-bridge/blob/b0cdcf8776dbe98fcb1519185edddbc4ce74fb5e/docs/consumer.md) | [docs/aer-route-v1.md](https://github.com/rmems/silicon-bridge/blob/b0cdcf8776dbe98fcb1519185edddbc4ce74fb5e/docs/aer-route-v1.md) | [examples/README.md](https://github.com/rmems/silicon-bridge/blob/b0cdcf8776dbe98fcb1519185edddbc4ce74fb5e/examples/README.md) | [src/fpga_bridge.rs](https://github.com/rmems/silicon-bridge/blob/b0cdcf8776dbe98fcb1519185edddbc4ce74fb5e/src/fpga_bridge.rs) | [docs/hardware-smoke-note.md](https://github.com/rmems/silicon-bridge/blob/b0cdcf8776dbe98fcb1519185edddbc4ce74fb5e/docs/hardware-smoke-note.md)
