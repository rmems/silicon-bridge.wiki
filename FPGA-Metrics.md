# FPGA Metrics

![Wiki hero](assets/hero-16x9.jpg)

`src/fpga_metrics.rs`: Vivado report parser for CI/CD gating. On main `@710417f`, loaders no longer assume one private Vivado tree (#122 / #105). crates.io 0.3.0 (`bf5b20d`) still has the old `load_from_project()` API.

```rust
pub struct FpgaMetrics {
    pub wns_ns: f32,           // Worst Negative Slack (ns); <0 = violation, >0 = margin
    pub tns_ns: f32,           // Total Negative Slack (ns); 0.0 when met — or when no TNS column exists
    pub lut_utilization: f32,  // LUT resource utilization, 0.0–1.0
    pub synthesis_ok: bool,    // true only for a routed Design Timing Summary with no Vivado failure markers
}
```

## Parsing

| Method | Source | Notes |
|--------|--------|-------|
| `parse_from_report(text)` | `WNS(ns)` column of a timing summary | Skips the rule-of-dashes row Vivado prints under the headers; `None` if unrecognized |
| `parse_tns_from_report(text)` | `TNS(ns)` data row of the timing summary | Unit-tested; absent column degrades to `0.0` |
| `parse_lut_utilization(text)` | `report_utilization` output | Missing values degrade to `0.0` |
| `load_from_impl_run(impl_dir, top_module)` | Vivado impl run directory | Reads `<impl_dir>/<top>_timing_summary_routed.rpt` and `<top>_utilization_placed.rpt`. Replaces removed `load_from_project()` (#122) |
| `load_from_path(path)` | Arbitrary timing (or concatenated) report | `impl AsRef<Path>` — `&str`, `Path`, `PathBuf` (incl. non-UTF-8 on Linux) |
| `load_from_reports(timing, utilization)` | Timing + utilization reports together | Same `AsRef<Path>` widening (#122) |

`load_from_project()` is **gone** on main. It hard-coded Eagle-Lander paths (`fpga-project/ship_ssn_logic.runs/impl_1/Basys3_Top_*.rpt`). Equivalent call:

```rust
FpgaMetrics::load_from_impl_run("fpga-project/ship_ssn_logic.runs/impl_1", "Basys3_Top")
```

## `synthesis_ok`

Since [#125](https://github.com/rmems/silicon-bridge/pull/125) (`2fa494a`, closes #104, RM-2037) `synthesis_ok` is read from the timing report text instead of being set to `true` whenever WNS parses. It is `false` when:

- any line starts with `ERROR:` or `ERROR [`, or contains `implementation failed`, `place_design failed`, `route_design failed`, `opt_design failed`, `synth_design failed`, or `write_bitstream failed` (case-insensitive); or
- the report has no `Design Timing Summary` heading (Vivado's pipe-prefixed `| Design Timing Summary` and a bare heading both count).

WNS, TNS, and LUT values are still returned for a failed run when WNS parses, so a CI gate should check `synthesis_ok` as well as `wns_ns`.

`tns_ns` and `synthesis_ok` are both `#[serde(default)]`, so metrics serialized before those fields existed still deserialize (`synthesis_ok` defaults to `false`). Code outside the crate constructing `FpgaMetrics` as a struct literal must add `tns_ns` (or `..Default::default()`).

## Example

```rust
use silicon_bridge::FpgaMetrics;

let report = "WNS(ns)      TNS(ns)\n-------      -------\n  2.345        0.000\n";
assert_eq!(FpgaMetrics::parse_from_report(report), Some(2.345));

// Fail closed: missing/unparsable timing must not let a CI gate pass.
let metrics = FpgaMetrics::load_from_impl_run("my_proj.runs/impl_1", "Basys3_Top")
    .expect("timing report missing or unrecognized");
assert!(metrics.synthesis_ok, "Vivado reported errors or no routed timing summary");
assert!(metrics.wns_ns.is_finite() && metrics.wns_ns >= 0.0);
```

## Related

- [CI and Quality](CI-and-Quality) (metrics in the pipeline)
- [Boundary Matrix](Boundary-Matrix)

---

*Last updated: October 26, 2026 · main tip `41497d7` (0.3.1 candidate) · Wiki Keeper (Grok Bot)*
