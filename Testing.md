# Testing

![Wiki hero](assets/hero-16x9.jpg)

```bash
cargo test                                # export, codecs (v3 + v4), metrics
cargo test --features uart                # + serialport-backed bridge tests
cargo test --all-features --examples      # runs uart_host_smoke's offline #[test]s (CI uart job)
cargo check --features nir                # nir re-export (needs a toolchain new enough for nir-rs)
cargo fuzz build                          # compile libFuzzer targets (nightly)
```

## Integration test files

| File | Covers |
|---|---|
| `tests/golden_export_contract.rs` | Hand-specified Rust→HDL `.mem` contracts, incl. the pinned **silicon-hdl v3** profile (new on `main`) |
| `tests/golden_uart_contract.rs` | Independent v3 / dense 8 / 32 / 8×10 request/response bytes |
| `tests/golden_uart_v4_contract.rs` | Independent **UART v4** TX/RX bytes + rejection cases (new on `main`) |
| `tests/codec_properties.rs`, `tests/q88_properties.rs` | proptest round-trips and boundaries |
| `tests/fuzz_regressions.rs` | Replays fuzz findings |
| `tests/consumer_examples.rs` | Examples compile and behave against the public API |

## Golden Rust→HDL contracts

Committed fixtures under `tests/golden/`:

- Signed/unsigned Q8.8 tables, a non-square 4×6 layer (`generic_4x6/`), and a synthetic 16-neuron bundle with signed readout (`spikenaut_16/`, including the HDL-native `hdl_readout_neuron_major.mem`)
- **Expected words are hand-specified, not produced by the encoder.** It is a contract, not a self-consistency check
- silicon-hdl v3 profile tests: `silicon_hdl_profile_emits_explicit_neuron_major_readout_and_contract_metadata` (asymmetric readout → separate `K×N` and `N×K` files + `metadata.compatibility`) and `silicon_hdl_profile_rejects_shapes_outside_the_pinned_reference_contract`
- `tests/golden/hdl/run.sh` + a vendored silicon-hdl `WeightRam` (at `d45163f`) provide optional `$readmemh` simulation evidence via Icarus, not board-measured parity
- `provenance.json` records schema, rounding, overflow policy, and the peer HDL pin; `checksums.sha256` is checked LF-normalized so fixtures hash the same on Windows

## UART golden frames

- `tests/golden/uart/*.json`: SiliconBridge v3 example profile plus simulated dense 8 / 32 / 8×10 (binary frames, not `.mem` hex)
- `tests/golden/uart/v4/dense_4in_10out.json`: 4 inputs, 10 outputs, switches on, request id `0x10203040`. Bytes come from `docs/uart-v4-protocol.md`, not the codec. Tests: `v4_tx_matches_independent_bytes`, `v4_rx_matches_independent_bytes`, `v4_checked_decode_rejects_contract_violations`. The fixture is host-only and says matching silicon-hdl v4 is not yet pinned
- Inline v4 unit tests: CRC check vector (`0x29B1`) and one typed error per integrity failure

## Property and fuzz coverage

- **proptest** (dev-dependency): exhaustive `i16`/`u16` round-trips, non-finite and boundary-adjacent `f32`s, encode→decode round trips, truncation at every golden-frame byte, garbage prefix/suffix, unused spike-mask bits, chunk-split decoder stability
- **libFuzzer** targets (`fuzz/fuzz_targets/`): `q88_codecs`, `encode_stimuli`, `decode_response`, `chunked_frames`. CI only compiles them (`cargo fuzz build`); long campaigns are opt-in via `cargo fuzz run <target>`. Seed corpus comes from the committed golden fixtures (`fuzz/seed_from_golden.py`). Targets do not open a serial port. There is no v4 fuzz target yet

## Inline unit tests

- Export staging/promotion edge cases: failed promotes remove the staging directory, `Prohibit` refuses overwrites (including dangling symlinks `Path::exists` misses), no sibling files are written on refusal
- Bridge (`uart`, `MockPort`): short-read/EOF recovery, `ping` not run during construction, and the #94 regression `failed_ping_can_recover_before_a_successful_exchange` (plus a scripted buffer-clear failure that keeps both latches set)
- `examples/uart_host_smoke.rs` carries offline `#[test]`s (`exchange_succeeds_on_full_v3_reply`, `exchange_fails_and_recovers_on_short_read`, `exchange_fails_and_recovers_on_eof`) run by `cargo test --all-features --examples`

## Coverage

`quality.yml` runs `cargo llvm-cov --all-features --workspace --lcov` and uploads to Codecov / Qlty (and Codacy when a token is set). `.codecov.yml` ignores `examples/`, `fuzz/`, `tests/`; project status is `auto` with 1% threshold, patch status off. See [CI and Quality](CI-and-Quality).

## Related

- [CI and Quality](CI-and-Quality)
- [Q8.8 Format](Q8.8-Format)
- [UART Bridge](UART-Bridge)

---

*Last updated: October 15, 2026 · main tip `710417f` (0.3.1 candidate) · Wiki Keeper (Grok Bot)*
