# Testing

![Wiki hero](assets/hero-16x9.jpg)

```bash
cargo test                       # export, codecs, metrics
cargo test --features uart       # + serialport-backed bridge tests
cargo fuzz build                 # compile libFuzzer targets (nightly)
```

## Golden Rust→HDL contracts

Committed fixtures under `tests/golden/`, asserted by `tests/golden_export_contract.rs`:

- Signed/unsigned Q8.8 tables, a non-square 4×6 layer, and a synthetic 16-neuron bundle with signed readout
- **Expected words are hand-specified, not produced by the encoder** — a contract, not a self-consistency check
- Independent UART request/response golden bytes for the SiliconBridge v3 example profile and simulated dense 8 / 32 / 8×10 profiles in `tests/golden/uart/` (binary frames, not `.mem` hex)
- `tests/golden/hdl/run.sh` + a vendored silicon-hdl `WeightRam` (at `d45163f`) provide optional `$readmemh` simulation evidence via Icarus — not board-measured parity
- The exporter `K×N` readout layout vs the silicon-hdl `OutputLayer` `N×K` addressing mismatch is recorded in the contract, not silently rewritten
- Golden fixtures hash as LF on Windows (line-ending-stable cross-platform)

## Property and fuzz coverage

- **proptest** (dev-dependency): exhaustive `i16`/`u16` round-trips, non-finite and boundary-adjacent `f32`s, encode→decode round trips, truncation at every golden-frame byte, garbage prefix/suffix, unused spike-mask bits, chunk-split decoder stability
- **libFuzzer** targets (`fuzz/fuzz_targets/`): `q88_codecs`, `encode_stimuli`, `decode_response`, `chunked_frames`. Compiled in CI (`cargo fuzz build`); long campaigns are opt-in via `cargo fuzz run <target>`. Seed corpus is the committed golden fixtures. Targets do not open a serial port
- `MemFileWriter` tests cover `.mem` + metadata JSON (#35); WNS parser unit tests (#28); UART codec fuzz + property coverage (#75)

## Inline unit tests

Inline `#[cfg(test)]` modules cover the export staging/promotion edge cases: failed promotes remove the staging directory, `Prohibit` refuses overwrites (including dangling symlinks `Path::exists` misses), and no sibling files are written on refusal.

## Related

- [CI and Quality](CI-and-Quality)
- [Q8.8 Format](Q8.8-Format)

---

*Last updated: September 16, 2026 · package tip `bf5b20d` (main)*
