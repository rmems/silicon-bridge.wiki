# Release readiness

[crates.io lists silicon-bridge 0.4.0](https://crates.io/crates/silicon-bridge/0.4.0) and declares Rust 1.88.0. The release note records maintainer approval and a passing Basys 3 UART host session. The smoke report identifies the tested host revision and programmed silicon-hdl bitstream. That evidence covers the recorded UART exchange on the reference board.

The 0.4.0 version in the current main manifest also contains changes after the published tag. Use [versioned API docs](https://docs.rs/silicon-bridge/0.4.0) for the release and [Parameter Export](Parameter-Export) for the newer main-branch profile and readback notes.

[Recorded hardware smoke](https://github.com/rmems/silicon-bridge/blob/b0cdcf8776dbe98fcb1519185edddbc4ce74fb5e/docs/hardware-smoke-note.md) | [Consumer guide](https://github.com/rmems/silicon-bridge/blob/b0cdcf8776dbe98fcb1519185edddbc4ce74fb5e/docs/consumer.md) | [Cargo manifest](https://github.com/rmems/silicon-bridge/blob/b0cdcf8776dbe98fcb1519185edddbc4ce74fb5e/Cargo.toml)
