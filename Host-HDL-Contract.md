# Host-HDL Contract

![Wiki hero](assets/hero-16x9.jpg)

Canonical doc: [`docs/host-hdl-contract.md`](https://github.com/rmems/silicon-bridge/blob/main/docs/host-hdl-contract.md). Added on `main` by #86 (silicon-hdl v3 profile) and revised by #88 (generic `reference` object). **Not in crates.io 0.3.0.**

This is a reproducible host-to-HDL interface for the reference silicon-hdl profile. It is not a physical-board claim and does not make arbitrary dense shapes FPGA-compatible.

## Contract identity

| Field | Value (constant) |
|---|---|
| Profile API | `ExportConfig::silicon_hdl_v3()` / `ExportContract::silicon_hdl_v3()` |
| Profile id | `silicon-hdl-v3-compatible` (`SILICON_HDL_V3_PROFILE_ID`) |
| Contract id | `silicon-bridge-silicon-hdl-v3-contract-v2` (`SILICON_HDL_V3_CONTRACT_ID`) |
| Metadata schema | `silicon-hdl-v3-profile-v2` (`SILICON_HDL_V3_SCHEMA_VERSION`) |
| Pinned silicon-hdl revision | `d45163f38ac1cd88f8a3918e3793a08ace85e132` (`SILICON_HDL_V3_SUPPORTED_REVISION`) |
| Dimensions | exactly 16 inputs, 16 hidden neurons, 3 output classes (`CompatibilityDimensions::SILICON_HDL_V3`) |
| Extra readout file | `hdl_readout_neuron_major.mem` (`SILICON_HDL_V3_READOUT_FILENAME`) |

Other shapes are rejected (`ExportError::UnsupportedCompatibilityShape`). The file layout is immutable for this profile (`ExportError::ImmutableFileLayout` if you try `with_files`). v1 manifests used a silicon-hdl-specific `silicon_hdl_revision` field; v2 replaces it with a generic `reference` object (`ContractReference { name, repository, revision }`).

## Numeric and memory layout

| Property | Contract |
|---|---|
| Word | signed two's-complement Q8.8, uppercase 16-bit hex, one per line |
| Quantization | `raw = trunc(value * 256)` toward zero |
| Overflow / non-finite | rejected before writing |
| Hidden weights | row-major `N×M`: `addr = neuron * input_channels + input` |
| Generic readout | class-major `K×N`: `addr = class * hidden_neurons + neuron` → `parameters_output_weights.mem` |
| silicon-hdl readout | neuron-major `N×K`: `addr = neuron * output_classes + class` → `hdl_readout_neuron_major.mem` |

The reference `OutputLayer` must read `hdl_readout_neuron_major.mem`, not `parameters_output_weights.mem`. For an asymmetric readout the two files differ on purpose.

## Emitted files

```mermaid
flowchart LR
    X["FpgaParameterExporter<br/>16 thresholds · 16×16 weights · 16 decay<br/>3×16 readout"] --> P["write_with_config(dir,<br/>ExportConfig::silicon_hdl_v3())"]
    P --> A["parameters.mem"]
    P --> B["parameters_weights.mem (N×M)"]
    P --> C["parameters_decay.mem"]
    P --> D["parameters_output_weights.mem (K×N)"]
    P --> E["hdl_readout_neuron_major.mem (N×K)"]
    P --> F["parameters.json<br/>metadata.compatibility"]
```

`report.written[4] == "hdl_readout_neuron_major.mem"`.

## `metadata.compatibility` (`CompatibilityMetadata`)

`contract_id`, `contract_version`, `profile`, `silicon_bridge_version`, `silicon_bridge_revision` (from `build.rs` → `SILICON_BRIDGE_GIT_REV`, or `unknown` in a packaged build), `reference`, `supported_dimensions`, `hidden_weights_layout`, `readout_source_layout` (`class_major_kxn`), `readout_hdl_layout` (`neuron_major_nxk`), `files`, `reset_assumption`, `timestep_assumption`, and `uart` (`UartContractMetadata`: protocol `SiliconBridge v3.0`, 16 inputs, 33-byte request, 36-byte response, sync byte, word byte order).

```bash
jq '.metadata.compatibility' fpga_output/parameters.json
```

## UART boundary

The profile uses the existing SiliconBridge v3.0 frame and does not change the wire protocol (it does not use [UART v4](UART-Bridge#uart-v4-codec-96)). The UART stimulus helper clamps to the v3 wire range, while `.mem` export uses the full signed range, so `-128.0` encodes differently on the two paths.

## What it proves / does not prove

Proves: a versioned, checked, simulation-oriented bundle for the pinned silicon-hdl contract, including the readout transpose. Rust tests pin the layout and metadata.

Does not prove: physical Basys 3 replay; board programming, pins, clocks, or timing closure; arbitrary dense dimensions on the FPGA; a new UART command/checksum/retry policy; NIR import.

## Related

- [Parameter Export](Parameter-Export)
- [Mem Files](Mem-Files)
- [Testing](Testing)
- [Release Readiness](Release-Readiness)

---

*Last updated: October 15, 2026 · main tip `710417f` (0.3.1 candidate) · Wiki Keeper (Grok Bot)*
