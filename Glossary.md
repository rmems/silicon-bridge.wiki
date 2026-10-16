# Glossary

![Wiki hero](assets/hero-16x9.jpg)

| Term | Definition |
|------|------------|
| **Q8.8** | 16-bit fixed point, scale 256; hardware `.mem` is **signed** two's-complement |
| **generic-dense-q88** | Default export profile (`generic-dense-q88`): framework-agnostic, no project tag, no declared timing |
| **`.mem`** | ASCII hex word file for Vivado/Quartus `$readmemh` |
| **Checked export** | `CheckedParameterExport::try_export` — validated bundle or typed `ParameterShapeError` |
| **Golden contracts** | Hand-specified Rust→HDL fixtures + optional Icarus simulation evidence |
| **WNS** | Worst Negative Slack (ns) from Vivado timing summary |
| **TNS** | Total Negative Slack (ns), summed over failing endpoints |
| **LUT** | LUT resource utilization (0.0–1.0) from `report_utilization` |
| **SiliconBridge** | UART protocol v3.0 (16-channel example host↔FPGA profile) |
| **UART v4** | Opt-in host-only framed protocol (`0x04`): length, `u32` request id, CRC-16/CCITT-FALSE; not compatible with current Basys 3 v3.0 firmware |
| **CRC-16/CCITT-FALSE** | poly `0x1021`, init `0xFFFF`, no reflection, xorout `0`; check `0x29B1` |
| **silicon-hdl-v3-compatible** | Pinned reference export profile (16/16/3) that also writes `hdl_readout_neuron_major.mem` |
| **Custom contract** | `ExportContract::custom`: caller-owned profile id, schema, files, `ReadoutContract` |
| **Activity latch** | `FpgaBridge::is_active`; cleared by a failed `ping`, restored by a successful `recover` (#94) |
| **Hardware gate** | Recorded Basys 3 UART host session in `docs/hardware-smoke-note.md` required before publishing 0.3.1 (#84) |
| **MSRV** | Minimum supported Rust version, `1.99.0` (raised from 1.88.0 in #123), enforced by the CI `msrv` job |
| **Codec / transport split** | `fpga_codec` (serialport-free frame layouts) vs `fpga_bridge` (`serialport` I/O, `uart` feature) |
| **Spikenaut-v2** | Historical export format version string; kept for compatibility (`spikenaut-v2-legacy`) |
| **target_latency_us** | Declared (never measured) design budget in metadata; 35.0 only on the legacy path |
| **silicon-hdl** | Companion RTL crate; source of truth for RAM widths and UART frames |

## See Also

- [Home](Home)
- [Q8.8 Format](Q8.8-Format)
- [Parameter Export](Parameter-Export)
- [UART Bridge](UART-Bridge)
- [Host-HDL Contract](Host-HDL-Contract)

---

*Last updated: October 15, 2026 · main tip `1bbb460` (0.3.1 candidate) · Wiki Keeper (Grok Bot)*
