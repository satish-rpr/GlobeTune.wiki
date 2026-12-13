# Troubleshooting

## “Connected to …, but no IQ samples arrived”

The server accepted TCP and sent its 12-byte `RTL0` header, but no IQ samples followed within ~5 seconds, so GlobeTune fails the connection instead of sitting silent. The dongle/server side is at fault, not the app's audio. Check on the server host:

- `lsusb` shows the RTL-SDR, and `rtl_tcp` is running with no errors in its log (`journalctl -u rtl_tcp` on systemd hosts) and no USB errors in `dmesg`
- No other process is using the dongle (dump1090, rtl_ais, GQRX, a second rtl_tcp client…). Only one client can stream at a time
- Restart the service: `sudo systemctl restart rtl_tcp`. If it still sends nothing, **unplug/replug the dongle** (or reboot the host) — a wedged USB device state clears on re-enumeration, and a plain service restart does not always do it
- Try the dongle on a **direct host port instead of a hub**, or a powered hub — repeated wedging after idle often traces back to hub power management
- Quick sanity check from any PC: connect to port 1234; IQ bytes should arrive immediately after the 12-byte header. Silent-then-reset after ~5 s means the device still isn't streaming

## No audio while “On air”

- The volume slider **is** your phone's media volume — check the slider position and the hardware rockers; the app can also be at 0% in its stored profile on first run
- Make sure the phone isn't muted and the app isn't playing to a disconnected Bluetooth device (system volume is per-output-device)

## “Connection lost” while tuning or listening

The stream endedmid-session (server stopped, dongle wedged, Wi-Fi drop). GlobeTune shows **Offline** and keeps the last frequency; tuning is rejected until you reconnect. Flip the power switch off/on to reconnect, and check the server per the first section above.

## No RDS shown

Many FM stations don't transmit RDS, and reception quality matters. “Waiting for RDS data” with good audio is normal on non-RDS stations. To verify the decoder without a station handy, use the synthetic `rtl_tcp` test stream described in the README's *Synthetic RDS verification* section — it produces red **STEREO**, PS `RDS TEST`, PI `1234`, PTY `POP MUSIC` (keep the volume low: it carries a continuous test tone).

## Building / regenerating the Android project

If you regenerate `src-tauri/gen/android` with `tauri android init`, re-apply the manual `MainActivity` changes:

- the `ACCESS_LOCAL_NETWORK` runtime request (Android 17/API 37 LAN access), and
- the `initNativeContext(applicationContext)` call that bridges the Android `Context` to Rust for media-volume control (`src-tauri/src/android_volume.rs`).

Without the second, the volume slider falls back to app-internal gain and won't move the phone's rocker volume.
