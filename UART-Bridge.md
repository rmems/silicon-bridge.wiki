# UART Bridge

![Wiki hero](assets/hero-16x9.jpg)

Three pieces, two of them feature-free:

| Piece | File | Feature | Notes |
|---|---|---|---|
| v3 / dense codecs | `src/fpga_codec.rs` | none | **`serialport`-free** frame encode/decode |
| v4 codec | `src/fpga_codec_v4.rs` (`pub mod fpga_codec_v4`, items also re-exported at crate root) | none | Host-only framed envelope with request id + CRC; opt-in, **on `main` only (not in 0.3.0)** |
| Transport | `src/fpga_bridge.rs` | **`uart`** | Blocking `serialport` I/O; speaks v3/dense only. No async runtime |

## v3 / dense codecs

| Item | Role |
|------|------|
| `DenseQ88Layout` | Frame geometry: `silicon_bridge_v3()` (16-channel example profile), `dense(input_channels, output_neurons)`, or `dense_with_switches(inputs, outputs, include_switches)` (new on `main`: the 16-bit switch field is optional) |
| `MAX_DENSE_CHANNELS` (`256`) | Inclusive software bound on both dimensions (`CodecError::ChannelLimit`) |
| `encode_stimuli(layout, stimuli)` | Checked TX: wrong length or non-finite stimuli → `CodecError` before any write |
| `encode_stimuli_legacy_v3(stimuli)` | Legacy 16-channel pad/truncate helper |
| `decode_response(layout, rx)` | RX → `StimulusResponse` (potentials, spike mask, optional switches) |
| `DENSE_Q88_SYNC` (`0xAA`) | TX sync byte |

SiliconBridge v3.0 is an explicit 16-channel example profile. TX is `0xAA` + 32 bytes (16 × **signed** Q8.8 stimuli as big-endian `i16`, `SILICON_BRIDGE_V3_TX_LEN = 33`). RX is 36 bytes (32 bytes potentials + 2 bytes spike flags + 2 bytes switches, `SILICON_BRIDGE_V3_RX_LEN = 36`). v3 replies are unframed: a correct length is not proof of a fresh, aligned reply. `dense_*` layouts are **example layouts with golden-byte evidence**. Changing host channel counts does not reconfigure an FPGA. Golden request/response bytes live in `tests/golden/uart/`.

## UART v4 codec (#96)

> [!WARNING]
> v4 is **not compatible** with the current Basys 3 SiliconBridge v3.0 firmware. Using it on hardware needs a separately pinned matching silicon-hdl implementation, which this crate does not claim. Spec: [`docs/uart-v4-protocol.md`](https://github.com/rmems/silicon-bridge/blob/main/docs/uart-v4-protocol.md).

Requests and replies share one envelope. Integers and Q8.8 words are big-endian.

| Offset | Size | Field | Contract |
|---:|---:|---|---|
| 0 | 1 | sync | `UART_V4_SYNC` = `0xAA` |
| 1 | 1 | version | `UART_V4_VERSION` = `0x04` |
| 2 | 2 | payload length | payload bytes only (`u16`) |
| 4 | 4 | request id | caller-selected `u32` request/tick id |
| 8 | length | payload | request: `input_channels` signed Q8.8 words (UART ±127.99 clamp) · reply: `output_neurons` potentials + `ceil(output_neurons/8)` spike-mask bytes + optional 16-bit switches |
| 8 + length | 2 | checksum | CRC-16/CCITT-FALSE |

`UART_V4_HEADER_BYTES = 8`, `UART_V4_CRC_BYTES = 2`. The CRC covers `version` through the last payload byte; it excludes sync and the CRC itself. Parameters: poly `0x1021`, init `0xFFFF`, no reflection, xorout `0x0000`. `crc16_ccitt_false(b"123456789") == 0x29B1`.

| Item | Role |
|------|------|
| `encode_request_v4(layout, request_id, stimuli)` | Runs the checked `encode_stimuli`, drops v3's sync byte, wraps the payload in the v4 envelope |
| `decode_response_v4(layout, expected_request_id, frame)` | Rejects, in order: wrong total length (truncation or trailing bytes), wrong sync, wrong version, wrong advertised payload length, request-id mismatch, CRC mismatch. Then decodes with `decode_response` |
| `tx_frame_len_v4` / `rx_frame_len_v4` | Total frame lengths for a layout |
| `crc16_ccitt_false(bytes)` | The checksum, exposed for firmware/test parity |

New `CodecError` variants: `WrongSync`, `UnsupportedVersion`, `WrongPayloadLength`, `RequestIdMismatch`, `ChecksumMismatch`. The request id is for correlation and freshness only. Neither it nor the CRC is authentication or replay protection. The codec does no I/O and never resends.

```rust
use silicon_bridge::{DenseQ88Layout, decode_response_v4, encode_request_v4};

let layout = DenseQ88Layout::dense(4, 10)?;
let tx = encode_request_v4(&layout, 0x1020_3040, &[-1.0, 0.5, 127.99, -0.00390625])?;
// tx == AA 04 0008 10203040 FF00 0080 7FFD FFFF 2D4B  (tests/golden/uart/v4/dense_4in_10out.json)
// ... caller-owned I/O ...
let reply = decode_response_v4(&layout, 0x1020_3040, &rx)?;
```

## Transport (`uart` feature)

```rust
use silicon_bridge::{FpgaBridge, SerialConfig};

let config = SerialConfig::new(115_200, std::time::Duration::from_millis(100))?;
// or SerialConfig::defaults() == DEFAULT_BAUD_RATE / DEFAULT_IO_TIMEOUT

// Explicit path: any caller-selected port name opens as-is, with no name filtering.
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
| `exchange(layout, stimuli)` | Full v3/dense round-trip → `StimulusResponse`; a failed write/read sets `needs_recovery` and does **not** resend |
| `exchange_legacy` | 16-channel legacy layout exchange (pad/truncate) |
| `process_stimuli` | **Legacy** wrapper over `exchange_legacy`, returns `ExchangeError` |
| `recover` / `needs_recovery` | Clears serial buffers. On success clears **both** latches (see below) |
| `ping` / `is_active` / `is_transport_open` | `ping` sends a real 16-channel `0.1` stimulus; transport-open is distinct from the activity latch |
| `ExchangeError`, `SerialError`, `SerialConfigError` | Typed errors with port and operation context |
| `FpgaBridge::new()` | **Legacy** probe helper (enumerates USB-serial-looking names, falls back to `/dev/ttyUSB0..2`) |

### Ping latch recovery (#94)

Before #94, a failed `ping()` set `active = false` and nothing set it back, so every later exchange returned `ExchangeError::NotActive`. Now a successful `recover()` clears the serial buffers, clears `needs_recovery`, **and** restores `active = true`. Recovery still does not resend the failed stimulus. If the buffer clear fails, both latches stay set and exchanges remain blocked. A regression test drives a failed ping through `recover()` to a successful exchange. Clearing host buffers cannot detect a stale same-length reply already sitting in the FPGA UART.

## Port discovery

`find_fpga_ports()` and `is_fpga_port_name()` classify names cross-platform: Linux `ttyUSB*`/`ttyACM*`, macOS `cu.usb*`/`tty.usb*`, Windows `COM<n>`. On Linux, enumeration typically needs `libudev` (installed in the CI `uart` and `msrv` jobs); opening a named path does **not**. `list_serial_ports()` returns enumerator errors instead of an empty list.

## Live hardware smoke

`examples/uart_host_smoke.rs` (`--features uart`) opens an **explicit** port (argument or `SILICON_BRIDGE_PORT`, optional `SILICON_BRIDGE_BAUD`), drains RX, runs one SiliconBridge v3.0 exchange, and prints one `PASS`/`FAIL` line. It never auto-probes and is not part of default CI. See [Release Readiness](Release-Readiness).

## Related

- [Q8.8 Format](Q8.8-Format) (signed UART clamp ±127.99)
- [Testing](Testing) (UART v3/v4 golden frames, fuzz)
- [Architecture](Architecture) (UART flow and latch diagrams)

---

*Last updated: October 15, 2026 · main tip `710417f` (0.3.1 candidate) · Wiki Keeper (Grok Bot)*
