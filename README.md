# Winter Hill Transmitter Monitor

Live DVB-T / DVB-T2 RF telemetry, bitrate metering, and MPEG PSI/SI analyzer running on a Raspberry Pi 5 with the Raspberry Pi TV HAT (Sony CXD2880).

Live dashboard: https://winterhilltxmon.co.uk

## Features
- Sweeps all 7 Winter Hill UHF multiplexes (COM4, COM5, BBC A, D3&4, BBC B HD, COM6, Local TV(Preston and Blackpool Mux) every 10 minutes via `dvbv5-zap` and `dvb-fe-tool`.
- Measures RF Signal Level (dBm), Carrier-to-Noise Ratio (C/N dB), Pre/Post-BER, UCB, total multiplex bitrate, and null-packet stuffing.
- Reconstructs and decodes MPEG-2 / DVB PSI & SI tables: PAT (`0x0000`), PMT, NIT (`0x0010`), SDT (`0x0011`), EIT Now & Next (`0x0012`), TDT/TOT (`0x0014`), and Private Sections (`0x05`).
- Probes elementary video and audio stream codec parameters via `ffprobe`.
- Renders a responsive multi-tab web dashboard served securely over Cloudflare Tunnel.
