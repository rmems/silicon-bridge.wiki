# UART Bridge

![Wiki hero](assets/hero-16x9.jpg)

Feature: **`uart`**. Codecs in `src/fpga_codec.rs` (**`serialport`-free**); transport in `src/fpga_bridge.rs` (blocking `serialport`). No async runtime is involved.

## Codecs vs transport

Frame encode/decode lives apart from the serial port so it builds, golden-tests, and fuzzes on any host without serial hardware:

| Item | Role |
|------|------|
| `DenseQ88Layout` | Frame geometry: `silicon_bridge_v3()` for the 16-channel example profile, or `dense(input_channels, output_neurons)` for arbitrary host codecs |
| `encode_stimuli(layout, stimuli)` | Checked TX: wrong length or non-finite stimuli → `CodecError` before any write |
| `encode_stimuli_legacy_v3(stimuli)` | Legacy 16-channel pad/truncate helper |
| `decode_response(layout, rx)` | RX → `StimulusResponse` (potentials, spike mask) |
| `DENSE_Q88_SYNC` (`0xAA`) | TX sync byte |

SiliconBridge v3.0 is an explicit 16-channel example profile: TX is `0xAA` + 32 bytes (16 × **signed** Q8.8 stimuli as `i16` big-endian, `SILICON_BRIDGE_V3_TX_LEN = 33`); RX is 36 bytes (32 bytes potentials + 2 bytes spike flags + 2 bytes switches, `SILICON_BRIDGE_V3_RX_LEN = 36`). `dense_*` layouts are **example layouts with golden-byte evidence**, not "this crate only works with Basys3" — changing host channel counts does not reconfigure an FPGA. Golden request/response bytes live in `tests/golden/uart/` (binary frames, not `.mem` hex).

## Transport

```rust
use silicon_bridge::{FpgaBridge, SerialConfig};

let config = SerialConfig::new(115_200, std::time::Duration::from_millis(100))?;
// or SerialConfig::defaults() == DEFAULT_BAUD_RATE / DEFAULT_IO_TIMEOUT

// Explicit path: any caller-selected port name opens as-is — no name filtering.
let mut bridge = FpgaBridge::open_with_config("/dev/ttyUSB0", config)?;
let mut bridge = FpgaBridge::builder("/dev/ttyUSB0")
    .baud_rate(115_200).timeout(timeout).open()?;

// Already-open transport (e.g. configured elsewhere):
let bridge = FpgaBridge::from_port_with_config(port, config)?;
```

| Item | Role |
|------|------|
| `FpgaBridge::open_with_config` / `builder` | Preferred: explicit port, baud, finite nonzero per-I/O timeout |
| `FpgaBridge::from_port` / `from_port_with_config` | Wrap an already-open `serialport` transport |
| `FpgaBridge::open` | Named port with defaults |
| `exchange(layout, stimuli)` | Full round-trip → `StimulusResponse`; a failed I/O sets `needs_recovery` and does **not** resend |
| `exchange_legacy` | 16-channel legacy layout exchange |
| `process_stimuli` | **Legacy** pad/truncate wrapper, now returns `ExchangeError` |
| `recover` / `needs_recovery` | Failure-latch recovery |
| `ping` / `is_active` / `is_transport_open` | Transport open is distinct from the `ping` activity latch |
| `ExchangeError`, `SerialError`, `SerialConfigError` | Typed errors with port and operation context |
| `FpgaBridge::new()` | **Legacy** probe helper (enumerates USB-serial-looking names, falls back to `/dev/ttyUSB0..2`) |

## Port discovery

`find_fpga_ports()` and `is_fpga_port_name()` classify names cross-platform: Linux `ttyUSB*`/`ttyACM*` (FTDI/CP210x, then CDC-ACM), macOS `cu.usb*`/`tty.usb*`, Windows `COM<n>`. On Linux enumeration typically needs `libudev` (installed in the CI uart job); opening a named path does **not**. `list_serial_ports()` returns enumerator errors instead of an empty list.

## Related

- [Q8.8 Format](Q8.8-Format) (signed UART clamp ±127.99)
- [Testing](Testing) (UART golden frames, fuzz)
- [Architecture](Architecture)

---

*Last updated: September 16, 2026 · package tip `bf5b20d` (main)*
