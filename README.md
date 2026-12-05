# Winter Hill Transmitter Monitor

Live DVB-T / DVB-T2 RF telemetry, bitrate metering, and MPEG PSI/SI analyzer running on a Raspberry Pi 5 with the Raspberry Pi TV HAT (Sony CXD2880).

Live dashboard: https://winterhilltxmon.co.uk

## Hardware & OS Stack
- **Compute:** Raspberry Pi 5 with NVMe SSD
- **Tuner:** Official Raspberry Pi TV HAT (Sony CXD2880 silicon demodulator via SPI)
- **Operating System:** Raspberry Pi OS Lite (64-bit, headless) — Debian 13 "Trixie" (13.7), Kernel `6.18.50+rpt-rpi-2712` (`aarch64`)

## Features
- Sweeps all 7 Winter Hill UHF multiplexes (COM4, COM5, BBC A, D3&4, BBC B HD, COM6, Local TV) every 10 minutes via `dvbv5-zap` and `dvb-fe-tool`.
- Measures RF Signal Level (dBm), Carrier-to-Noise Ratio (C/N dB), Pre/Post-BER, UCB, total multiplex bitrate, and null-packet stuffing.
- Reconstructs and decodes MPEG-2 / DVB PSI & SI tables: PAT (`0x0000`), PMT, NIT (`0x0010`), SDT (`0x0011`), EIT Now & Next (`0x0012`), TDT/TOT (`0x0014`), and Private Sections (`0x05`).
- Probes elementary video and audio stream codec parameters via `ffprobe`.
- Renders a responsive multi-tab web dashboard served securely over Cloudflare Tunnel.

## Configuration
Optional environment variables:

| Variable | Used by | Default | Meaning |
|---|---|---|---|
| `WINTERHILL_CAPTURE_SECONDS` | `scanner.py` | `8.5` | How long to record each multiplex. Raise it to catch tables that repeat less often. Values are clamped to 1–60 s. |
| `WINTERHILL_BIND` | `web_server.py` | `0.0.0.0` | Address the dashboard listens on. Set `127.0.0.1` to keep it on the Pi only (e.g. behind a reverse proxy). |
| `WINTERHILL_PORT` | `web_server.py` | `8080` | Port the dashboard listens on. |

Each multiplex's capture time adds to the sweep, on top of tuning and probing, so a sweep of all 7 multiplexes must still finish within the 10-minute interval.
