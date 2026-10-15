# FPGA Metrics

![Wiki hero](assets/hero-16x9.jpg)

`src/fpga_metrics.rs`: Vivado report parser for CI/CD gating. Unchanged between crates.io 0.3.0 (`bf5b20d`) and main `09b6278`.

```rust
pub struct FpgaMetrics {
    pub wns_ns: f32,           // Worst Negative Slack (ns); <0 = violation, >0 = margin
    pub tns_ns: f32,           // Total Negative Slack (ns); 0.0 when met — or when no TNS column exists
    pub lut_utilization: f32,  // LUT resource utilization, 0.0–1.0
    pub synthesis_ok: bool,
}
```

## Parsing

| Method | Source | Notes |
|--------|--------|-------|
| `parse_from_report(text)` | `WNS(ns)` column of a timing summary | Skips the rule-of-dashes row Vivado prints under the headers; `None` if unrecognized |
| `parse_tns_from_report(text)` | `TNS(ns)` data row of the timing summary | Unit-tested; absent column degrades to `0.0` |
| `parse_lut_utilization(text)` | `report_utilization` output | Missing values degrade to `0.0` |
| `load_from_project()` | Default project report path | e.g. `.../impl_1/Basys3_Top_timing_summary_routed.rpt` |
| `load_from_path(path)` | Arbitrary report file | |
| `load_from_reports(...)` | Timing + utilization reports together | |

`tns_ns` is `#[serde(default)]`, so metrics serialized before the field existed still deserialize. Code outside the crate constructing `FpgaMetrics` as a struct literal must add `tns_ns` (or `..Default::default()`).

## Example

```rust
use silicon_bridge::FpgaMetrics;

let report = "WNS(ns)      TNS(ns)\n-------      -------\n  2.345        0.000\n";
assert_eq!(FpgaMetrics::parse_from_report(report), Some(2.345));
```

## Related

- [CI and Quality](CI-and-Quality) (metrics in the pipeline)
- [Boundary Matrix](Boundary-Matrix)

---

*Last updated: October 14, 2026 · main tip `09b6278` (0.3.1 candidate) · Wiki Keeper (Grok Bot)*
