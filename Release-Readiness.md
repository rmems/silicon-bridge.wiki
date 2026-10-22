# Release Readiness

![Wiki hero](assets/hero-16x9.jpg)

Canonical checklist: [`docs/release-readiness.md`](https://github.com/rmems/silicon-bridge/blob/main/docs/release-readiness.md). Completing it does **not** publish the crate. `cargo publish` is a separately authorized maintainer action, never something a CI job or agent session does on its own.

## Registry state vs. the tree

| Source | What it says (checked 2026-10-22) |
|---|---|
| crates.io API | **0.3.0** only, published 2026-09-17 12:16 PM CT by `rmems`, not yanked, `rust_version` 1.88.0; its `.cargo_vcs_info.json` points at `bf5b20d`. docs.rs serves 0.3.0 |
| GitHub | Tag and Release `v0.3.0` exist |
| `Cargo.toml` on `main` | `version = "0.3.1"`, the **unpublished** candidate |
| README / `src/lib.rs` rustdoc / `docs/consumer.md` / `docs/release-readiness.md` on `main` | Corrected in #124 (`72e2381`): 0.3.0 is the live registry release (`silicon-bridge = "0.3.0"`, no `nir`, none of the unreleased changes), 0.3.1 is the unpublished candidate, git/path for unreleased `main`. The README badge is now the live crates.io version badge. `docs/release-readiness.md` records the registry check of 2026-10-20 |
| `CHANGELOG.md` | The 0.3.0 entry keeps its packaging-time "registry returned 404" text, with a *Publication update* note (#124) that 0.3.0 was published 2026-09-17 ahead of the #84 hardware gate |
| Issue [#84](https://github.com/rmems/silicon-bridge/issues/84) | Open ("Prove silicon-bridge on Digilent Basys 3 before crates.io 0.3.0") |

> [!NOTE]
> Everything merged after `bf5b20d` (silicon-hdl v3 profile, custom contracts, `nir` feature, UART v4, ping-latch recovery, MSRV job, coverage) is **only on `main`**. A registry `silicon-bridge = "0.3.0"` dependency does not have it.

## Checklist outline

1. **Choose the version from registry state**: fetch `https://crates.io/api/v1/crates/silicon-bridge`, pick the next unoccupied semver, set it on the exact candidate commit, and on that same commit rewrite README, crate rustdoc, and `docs/consumer.md` to `silicon-bridge = "0.3.1"` and update the registry paragraph in `docs/release-readiness.md` (both docs ship in the tarball; tarballs and docs.rs builds are immutable).
2. **Supported Rust**: MSRV `1.99.0` (raised from 1.88.0 in #123) enforced by the CI `msrv` job; build and test default features on 1.99.0 or newer; `nir` feature validated on stable only (`nir-rs = 0.4.5` has a higher MSRV).
3. **License and package contents**: both licenses ship; review the `include` allow-list; `cargo package --list` must not list `.github/`, `AGENTS.md`, or secrets.
4. **Checks on the candidate commit**: fmt, clippy, `cargo test`, `cargo check --features nir`, `uart` check/test, rustdoc `-D warnings`, the three offline examples, `cargo package --list`, `cargo publish --dry-run`. No FPGA flashing or UART stimuli here.
5. **Hardware-evidence gate** (below).
6. **Packaged-crate smoke**: `bash scripts/smoke-packaged-consumer.sh` builds an out-of-tree crate against the unpacked package. Not registry proof.
7. **After an authorized publish**: confirm crates.io and docs.rs, then repeat the smoke from the registry.
8. **Out of scope**: NIR HDF5 I/O (#15), flashing silicon-hdl / building the bitstream, changing the CI matrix (#24).

## §5 Basys 3 UART hardware gate (#95, issue #84)

Before the authorized publish of the 0.3.1 candidate, **all** must hold:

1. [`docs/hardware-smoke-note.md`](https://github.com/rmems/silicon-bridge/blob/main/docs/hardware-smoke-note.md) records a **passing** silicon-bridge UART host session on the reference Basys 3 (Artix-7 `XC7A35T-1CPG236C`, silicon-hdl `spikenaut_soc_basys3_top`), with every field filled and `Result` exactly `PASS`.
2. The note's **Candidate SHA** is the commit being tagged and published, not the note's own later commit.
3. The note's Status line and the "Host-session evidence" row in `docs/consumer.md` agree with the result.
4. A maintainer records explicit go-ahead in the note.

**Current status at `72e2381`: "not yet recorded."** No silicon-bridge UART host session is on file.

### Evidence chain

```mermaid
flowchart LR
    A["write_generic / agreed profile<br/>→ parameters*.mem"] --> B["Vivado bitstream<br/>spikenaut_soc_basys3_top"]
    B --> C["Flash Basys 3"]
    C --> D["uart_host_smoke<br/>(explicit port, one v3.0 exchange)"]
    D --> E["PASS/FAIL line →<br/>hardware-smoke-note.md"]
```

Only step D runs from this repo:

```bash
SILICON_BRIDGE_PORT=/dev/ttyUSB0 bash scripts/smoke-hardware-uart.sh
# optional: SILICON_BRIDGE_BAUD=115200
```

The script refuses to run with uncommitted changes under `Cargo.toml`, `Cargo.lock`, `examples/uart_host_smoke.rs`, or `src/`, and refuses without an explicit port (it never auto-probes). It runs `cargo run --features uart --example uart_host_smoke` against that port.

**What a PASS proves:** one live host session on one named board (open port, send one SiliconBridge v3.0 stimulus frame, decode one v3.0 reply). **What it does not prove:** multi-board support, timing closure, registry state, or that the silicon-hdl LED-heartbeat smoke ([silicon-hdl#68](https://github.com/rmems/silicon-hdl/issues/68)) is a UART session (it is not).

## Related

- [CI and Quality](CI-and-Quality)
- [UART Bridge](UART-Bridge)
- [Getting Started](Getting-Started)

---

*Last updated: October 22, 2026 · main tip `72e2381` (0.3.1 candidate) · Wiki Keeper (Grok Bot)*
