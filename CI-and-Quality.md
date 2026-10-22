# CI and Quality

![Wiki hero](assets/hero-16x9.jpg)

Two workflows run on every `push` to `main` and every `pull_request`. There is **no `branches` filter on PRs**, so stacked PRs are built too. All third-party actions are pinned by commit SHA, and checkouts use `persist-credentials: false`.

## `ci.yml`

| Job | Runs on | Steps |
|-----|---------|-------|
| **msrv** (1.99.0) | ubuntu-latest | Toolchain pinned to `1.99.0` and verified with `rustc --version`; `libudev-dev`; `cargo check --all-targets`, `cargo test`, then the same with `--features uart`. **No `nir`** (#97) |
| **fmt** | ubuntu-latest | `cargo fmt --check` + the fuzz manifest |
| **test** | ubuntu, macOS, **Windows** (`fail-fast: false`) | Default features: clippy `-D warnings`, build, `cargo test` |
| **uart** | ubuntu-latest | `libudev-dev`, then **all features** (incl. `nir`): clippy, `cargo check --features uart`, `cargo test --all-features`, `cargo test --all-features --examples`, `cargo doc --no-deps --features uart` with `RUSTDOCFLAGS=-D warnings` |
| **fuzz-build** | ubuntu-latest (nightly) | `cargo +nightly fuzz build --dev --sanitizer none`: compile only |

### MSRV policy (#97, #123)

`rust-version = "1.99.0"` (stable as of 2026-10-01), raised from 1.88.0 by explicit decision in #123. No code needs it: the language features in use (edition 2024 + `if`/`let` chains) only need 1.88.0, and the dependency graph alone would build on 1.85.0. Consumers on older toolchains must stay on 0.3.0. The dedicated `msrv` job keeps it from drifting. The moving `stable` lane is separate. The optional `nir` feature is excluded from the MSRV job because `nir-rs` declares a higher MSRV; it is validated on stable only. Raising MSRV needs an explicit decision plus `Cargo.toml`, README, `docs/release-readiness.md`, and a CHANGELOG **Changed** entry.

## `quality.yml` (#89)

| Job | When | What |
|---|---|---|
| **coverage** | push + PR | `cargo llvm-cov --all-features --workspace --lcov` → `lcov.info`; upload to **Codecov** (OIDC; tokenless public path for forks; `continue-on-error` for Dependabot/fork PRs), **Qlty** (OIDC; skipped for forks and Dependabot), **Codacy** coverage only if `CODACY_PROJECT_TOKEN` is set |
| **codacy-analysis** | push to `main` only | Codacy Analysis CLI, only if `CODACY_PROJECT_TOKEN` is set |

`.codecov.yml`: project status `target: auto`, `threshold: 1%`, patch status off, ignores `examples/**`, `fuzz/**`, `tests/**`. No long-lived Codecov or Qlty tokens are stored.

## Other automation

- `project-hardware.yml` syncs open/closed issues to the **rmems** Hardware project board and fails soft without a token.
- Dependabot covers **cargo** and **GitHub Actions** (grouped). Recent bumps: `nir-rs` `=0.4.5` (#117), `sha2` 0.11, codecov-action, `taiki-e/install-action` (#115), `dtolnay/rust-toolchain` (#116).
- **DeepSource** analyzers: `rust` and `secrets` (`.deepsource.toml`). **Codacy** keeps repo exclusions in `.codacy.yml` (`AGENTS.md`, `REVIEW.md`, `CHANGELOG.md`).
- Repo tooling, not crate features: `.coderabbit.yaml` (CodeRabbit "chill" auto-review with Rust path instructions: MSRV lane, `nir` exception, no `unsafe`, `uart` gating), `.agents/setup` (Amp orb setup script: apt deps, Rust stable + 1.99.0, `cargo check --all-targets --all-features`), `CLAUDE.md` loaded from `AGENTS.md`.

## Quality bar

- `#![forbid(unsafe_code)]`, `#![deny(missing_docs)]`
- Review checklist in `AGENTS.md` / `REVIEW.md` (no relative license links in rustdoc, which break on docs.rs; SPDX headers)
- Release gating: `cargo package` allow-list (`docs/consumer.md`, `export-profiles.md`, `hardware-smoke-note.md`, `host-hdl-contract.md`, `uart-v4-protocol.md`, `release-readiness.md`, and `examples/` ship; `docs/logo.png` and agent files stay out); `scripts/smoke-packaged-consumer.sh` builds an out-of-tree crate against the package. See [Release Readiness](Release-Readiness)

## Local bar

```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
cargo test --features uart
cargo check --features nir
```

## Related

- [Project Structure](Project-Structure)
- [Testing](Testing)
- [Release Readiness](Release-Readiness)

---

*Last updated: October 22, 2026 · main tip `72e2381` (0.3.1 candidate) · Wiki Keeper (Grok Bot)*
