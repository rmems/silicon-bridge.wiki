# Architecture

![Wiki hero](assets/hero-16x9.jpg)

## Placement

```text
trained SNN parameters (float thresholds, weights, decay, from any trainer)
              │
              ▼
      silicon-bridge   ──.mem / parameters.json / UART frames──►  silicon-hdl (FPGA RTL)
              ▲
              └── Vivado timing / utilization report text (CI gate)
```

This is the host-side **deployment** layer: encode, validate, file I/O, optional UART, and timing metrics. It does not train networks and does not synthesize RTL. The default export profile (`generic-dense-q88`) is framework-agnostic: no project branding, no declared timing, no stdout.

## Layer split

| Layer | Module | Role |
|-------|--------|------|
| Export profiles / contracts | `export_profile.rs` (private submodule of `fpga_export` via `#[path]`) | `ExportProfile`, `ExportContract` (incl. `custom`), `ExportConfig`, `ReadoutContract`, `CompatibilityMetadata`, profile ids and schemas |
| Parameter export | `fpga_export.rs` | Checked export, Q8.8 encoders, `.mem` writers, metadata; re-exports the profile types |
| UART v3/dense codecs | `fpga_codec.rs` | `DenseQ88Layout`, `encode_stimuli` / `decode_response`, **`serialport`-free** |
| UART v4 codec | `fpga_codec_v4.rs` (`pub mod`) | Framed envelope + request id + CRC-16/CCITT-FALSE around the dense payload; host-only, **`serialport`-free** |
| UART transport | `fpga_bridge.rs` (`uart` feature) | `serialport`-backed blocking I/O, explicit port config, recovery/ping latches; speaks v3/dense only |
| Metrics | `fpga_metrics.rs` | Vivado timing-summary + utilization parsing; `load_from_impl_run` / `AsRef<Path>` loaders (#122) |
| NIR interop | `lib.rs` (`nir` feature) | `pub use nir_rs as nir`, type surface only |
| Build provenance | `build.rs` | Sets `SILICON_BRIDGE_GIT_REV` (or `unknown`) for profiled export metadata |

Codecs and transport are separate concerns: frame codecs build, fuzz, and golden-test on any host without serial hardware.

## Export flow

```mermaid
flowchart LR
    F["f32 thresholds / weights / decay<br/>(+ optional K×N readout)"] --> E[FpgaParameterExporter]
    E --> V{"CheckedParameterExport<br/>shape · finite · range"}
    V -- error --> X["ParameterShapeError /<br/>ExportError"]
    V -- ok --> C["ExportConfig<br/>(ExportContract)"]
    C --> S[".silicon-bridge-staging-*<br/>in output_dir"]
    S --> P["promote into place<br/>(OverwritePolicy)"]
    P --> M1["parameters.mem<br/>parameters_weights.mem<br/>parameters_decay.mem"]
    P --> M2["parameters_output_weights.mem<br/>(K×N, when supplied/required)"]
    P --> M3["hdl_readout_neuron_major.mem<br/>(N×K, silicon-hdl v3 only)"]
    P --> J["parameters.json<br/>(FpgaMetadata, compatibility)"]
    P --> R[ExportReport]
```

The write path validates before touching the filesystem, stages the whole bundle, then promotes it. Contracts pick the file names, readout rule, overwrite default, and metadata. See [Parameter Export](Parameter-Export).

## UART flow

```mermaid
flowchart LR
    S["stimuli: &[f32]"] --> L[DenseQ88Layout]
    L --> E3["encode_stimuli<br/>0xAA + signed Q8.8 BE words"]
    L --> E4["encode_request_v4<br/>0xAA · 0x04 · len · request_id · payload · CRC16"]
    E3 --> B["FpgaBridge::exchange<br/>(uart feature)"]
    B --> D3["decode_response"]
    E4 -. "host-only: caller-owned I/O,<br/>no FpgaBridge path" .-> D4["decode_response_v4<br/>length · sync · version · id · CRC"]
    D4 --> D3
    D3 --> R["StimulusResponse<br/>potentials · spikes · switches"]
```

v4 reuses the v3 dense payload (v3's frame minus its leading sync byte) and, after its envelope checks pass, hands the reply payload to the same `decode_response`. `FpgaBridge` only drives the v3/dense frames.

## Transport latches

```mermaid
stateDiagram-v2
    [*] --> Ready: open / from_port (active=true)
    Ready --> NeedsRecovery: write/read error in exchange (needs_recovery=true)
    Ready --> Inactive: ping fails (active=false, needs_recovery=true)
    NeedsRecovery --> Ready: recover() ok
    Inactive --> Ready: recover() ok (restores active, #94)
    NeedsRecovery --> NeedsRecovery: recover() clear fails
    Inactive --> Inactive: recover() clear fails
```

While a latch is set, `exchange` returns `ExchangeError::NotActive` or `ExchangeError::NeedsRecovery` without touching the port. `recover()` clears the serial buffers and never resends the failed stimulus.

## Metrics flow

```mermaid
flowchart LR
    D["impl_dir + top_module<br/>load_from_impl_run"] --> R["top_timing_summary_routed.rpt<br/>top_utilization_placed.rpt"]
    P["AsRef Path loaders<br/>load_from_path / load_from_reports"] --> FM[FpgaMetrics]
    R --> FM
    FM --> G["CI gate<br/>(WNS required; TNS/LUT 0.0 = not reported)"]
```

`load_from_project()` (fixed Eagle-Lander `fpga-project/.../Basys3_Top_*.rpt` paths) was removed in #122; use `load_from_impl_run` or the `AsRef<Path>` loaders.

## Owns

- Signed two's-complement Q8.8 export encoding and parameter bundles
- Vivado/Quartus `$readmemh` `.mem` generation and `parameters.json` metadata
- Named and caller-defined export contracts with validated filenames, overwrite policy, deterministic timestamps
- The pinned silicon-hdl v3 host contract (dimensions, readout transpose, metadata)
- UART host frame codecs (v3/dense and v4) and the feature-gated blocking transport
- Golden Rust→HDL export contracts with Icarus evidence; UART v3/v4 golden frames
- WNS/TNS/LUT parsing for CI gates

## Does not own

| Area | Owner |
|------|--------|
| Neuron dynamics / training | neuromod, plasticity-lab, etc. |
| SystemVerilog / Vivado projects | **silicon-hdl** (RAM widths, UART frames, `$signed` contract) |
| Sensory encoding / MoE extract | axon-encoder, engram-parser |
| NIR interchange I/O | **nir-rs** (optional type re-export only; no HDF5 decode here) |
| Daemon lifecycle | brainstem-daemon |

## Related

- [Boundary Matrix](Boundary-Matrix)
- [Parameter Export](Parameter-Export)
- [Host-HDL Contract](Host-HDL-Contract)
- [UART Bridge](UART-Bridge)
- [Ecosystem](Ecosystem)

---

*Last updated: October 22, 2026 · main tip `72e2381` (0.3.1 candidate) · Wiki Keeper (Grok Bot)*
