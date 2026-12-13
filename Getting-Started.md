# Getting Started

## What you need

- An **Android** phone (the app targets API 26+), or iOS with a macOS/Xcode build setup.
- An **RTL-SDR** dongle on a host running **`rtl_tcp`**, reachable from the phone over the LAN (default port **1234**).
- Note: `rtl_tcp` serves **one client at a time** — close other clients (SDR#, GQRX, browsers holding the stream) before connecting GlobeTune.

A minimal server run looks like:

```sh
rtl_tcp -a 0.0.0.0 -p 1234
```

## First connection

1. Open GlobeTune. A default tuner profile is created for you.
2. Scroll to **RTL-SDR tuner**, enter the server's IP/hostname and port, and press **Save tuner**.
3. Flip the power switch to **ON** (or press **Connect**).
   - GlobeTune waits for the first IQ samples after the server header. If none arrive within ~5 seconds it reports *“Connected to …, but no IQ samples arrived…”* and shows **Offline** — that means the server accepted the connection but the dongle is not streaming. See [Troubleshooting](Troubleshooting).
4. Tune with the big knob: **one detent = 100 kHz**, **one revolution = 1 MHz**. The pointer lands on one of the 10 uniform ticks per step.
5. Set the volume with the slider on the left. On Android this is the phone's media volume (the rocker volume); connecting adopts your phone's current level rather than forcing a stored one.
6. Save favourite frequencies with **Save current FM** or **+ Add station**, then tap a saved station any time to tune straight to it.

Everything (frequency, volume, AGC toggles, server address, stations) is saved per tuner profile and restored on the next launch. The app never auto-connects — flip the switch when you want to listen.

## Building from source

Requirements: Node.js, Rust (with Android NDK + JDK for Android builds; macOS/Xcode for iOS).

```sh
npm install
npm run tauri android dev      # Android (device/emulator attached)
npm run tauri android build    # release APK/AAB
```

`npm run tauri android build -- --apk --target aarch64` builds an ARM64-only APK. Sign release artifacts with your own keystore before publishing. Full details, tests, and the synthetic-RDS verification workflow are in the [README](https://github.com/satish-rpr/GlobeTune#build-and-run).
