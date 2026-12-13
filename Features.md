# Features

## Radio

- **FM only:** 87.5–108.0 MHz, 100 kHz tuning/station spacing
- **Tuning knob:** endless rotary encoder, **1 detent = 100 kHz**, **1 revolution = 1 MHz**, with 10 uniform full-circle ticks (one per detent)
- **Stereo FM with mono fallback** and **50 µs de-emphasis**; red **STEREO** / yellow **MONO** pilot indicator
- **Live RDS:** PI code, PS name, RadioText marquee (short text stays centred and still), and PTY name (e.g. “POP MUSIC”)
- **Connection health:** connecting waits for the first IQ chunk (~5 s); mid-stream losses flip the status to **Offline** with a clear alert, and tuning against a dead stream is rejected instead of silently drifting

## Volume

- Mechanical-style slider (0–100%) with a triangular wedge ramp showing the level
- On Android the slider drives the device **media volume** (the hardware-rocker volume) through a small JNI bridge to `AudioManager`; it also follows rocker changes while the app is open
- Turning the radio on **adopts your phone's current volume level** — it does not force a stored value. Moving the slider sets the system volume and stores it in the tuner profile

## Tuners and stations

- Multiple named **tuner profiles**, each persisting: current frequency, volume, RTL AGC, Tuner AGC, server host/port, tuner name, active station, and saved stations
- **RTL AGC** (RTL-SDRBlog AGC) and **Tuner AGC** (automatic tuner gain) checkboxes, both defaulting to checked; with Tuner AGC off, a conservative mid-range manual gain is applied
- Saved stations carry rich fields: name, frequency, notes, genre, call sign, RDS name, city/state/country, logo/website/stream URLs, and a favourite flag — with search, favourites-only filter, editing, and one-touch tuning

## Limits (today)

- Manual connect only — no auto-reconnect, scanning, squelch, or RDS Alternative-Frequency following
- RDS shows PI/PS/RadioText/PTY; traffic announcements, clock-time, and programme-service parsing beyond that are not implemented
- CCIR FM band only (no OIRT/Japanese bands, 75 µs regions, or 50 kHz spacing)
- No station-logo upload (image URLs only); iOS builds require macOS with Xcode
