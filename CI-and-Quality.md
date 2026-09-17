# CI and Quality

![Wiki hero](assets/hero-16x9.jpg)

## GitHub Actions (`ci.yml`)

Triggers: `push` to `main` (post-merge) and all `pull_request`s — **no `branches` filter on PRs**, so stacked PRs are built too (a stacked change can no longer reach `main` having never been built).

| Job | Runs on | Steps |
|-----|---------|-------|
| **fmt** | ubuntu-latest | `cargo fmt --check` (+ fuzz-target manifest) |
| **test** | ubuntu, macOS, **Windows** | Default features (no `uart`): clippy `-D warnings`, build, `cargo test` |
| **uart** | ubuntu-latest | `libudev-dev` install, then **all features**: clippy, `cargo check --features uart`, `cargo test --all-features`, `cargo doc --no-deps --features uart` with `RUSTDOCFLAGS=-D warnings` |
| **fuzz-build** | ubuntu-latest (nightly) | `cargo +nightly fuzz build --dev --sanitizer none` — compile libFuzzer targets only |

`persist-credentials: false` on checkout. `project-hardware.yml` syncs open/closed issues to the **rmems** Hardware project board and fails soft without a token. Dependabot covers **cargo** and **GitHub Actions** (grouped, capped).

## DeepSource

Analyzers: **rust** and **secrets** (`.deepsource.toml`). Qodana is gone (Cloud membership expired — removed from all repos). Codacy config (`exclude_patterns`) remains in-tree.

## Quality bar

- Toolchain: GitHub Actions `stable`; language floor `rust-version = "1.88.0"` (validated on 1.88.0 and 1.98.1 for the 0.3.0 candidate)
- `#![forbid(unsafe_code)]`, `#![deny(missing_docs)]`
- Doc and unsafe conventions enforced by crate lints (#42); review checklist in `AGENTS.md`/`REVIEW.md` (no relative license links in rustdoc — they break on docs.rs; SPDX headers)
- Release gating: `cargo package` allow-list (docs logo/agents files stay out; `docs/consumer.md`, `docs/export-profiles.md`, `examples/` ship), `scripts/smoke-packaged-consumer.sh` builds an out-of-tree crate against the package

## Local bar

```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
cargo test --features uart
```

## Related

- [Project Structure](Project-Structure)
- [Testing](Testing)

---

*Last updated: September 16, 2026 · package tip `bf5b20d` (main)*
