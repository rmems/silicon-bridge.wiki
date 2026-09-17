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
| **Codec / transport split** | `fpga_codec` (serialport-free frame layouts) vs `fpga_bridge` (`serialport` I/O, `uart` feature) |
| **Spikenaut-v2** | Historical export format version string; kept for compatibility (`spikenaut-v2-legacy`) |
| **target_latency_us** | Declared (never measured) design budget in metadata; 35.0 only on the legacy path |
| **silicon-hdl** | Companion RTL crate; source of truth for RAM widths and UART frames |

## See Also

- [Home](Home)
- [Q8.8 Format](Q8.8-Format)
- [Parameter Export](Parameter-Export)
- [UART Bridge](UART-Bridge)

---

*Last updated: September 16, 2026 · package tip `bf5b20d` (main)*
