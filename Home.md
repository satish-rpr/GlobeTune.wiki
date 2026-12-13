<p align="center">
  <img src="icon.png" alt="GlobeTune icon" width="128">
</p>

# GlobeTune Wiki

**GlobeTune** is an Android + iOS **FM-only radio** app for an **`rtl-tcp`** server. It turns an RTL-SDR connected to a server (for example a Raspberry Pi running `rtl_tcp`) into a pocket FM receiver with a mechanical radio-style interface: a large tuning knob, a volume slider, stereo/RDS display, tuner profiles, and saved stations.

## Quick start

1. Make sure your `rtl_tcp` server is reachable on the LAN and serving its single client slot.
2. In GlobeTune, set the server IP/hostname and port in your tuner profile, **Save tuner**, then flip the power switch (or press **Connect**).
3. Turn the **Tune** knob — one detent = 100 kHz, one full revolution = 1 MHz.
4. Use the **Volume** slider (left). On Android it controls the phone's own media volume — the same level as the hardware volume rockers.

See [Getting Started](Getting-Started) for setup and build details.

## Highlights

- FM broadcast band only: **87.5–108.0 MHz**, **100 kHz** steps
- **Stereo FM with mono fallback**, 50 µs de-emphasis
- **Live RDS**: PI code, PS station name, RadioText, and program type (PTY), with a scrolling marquee that holds short text still
- Red **STEREO** / yellow **MONO** indicator
- **RTL AGC** and **Tuner AGC** checkboxes (both default on)
- Multiple named tuner profiles with per-tuner persisted frequency, volume, AGC settings, server address, and saved stations
- Explicit connect/disconnect via the power switch — no auto-connect on startup

## Pages

- [Getting Started](Getting-Started) — requirements, server setup, first connection, building from source
- [Features](Features) — what the radio does today, and its limits
- [Troubleshooting](Troubleshooting) — “no IQ samples arrived”, silent audio, connection-lost errors, synthetic RDS testing without a station

The full project README (build instructions, architecture, test suite) lives in the main repository: https://github.com/satish-rpr/GlobeTune
