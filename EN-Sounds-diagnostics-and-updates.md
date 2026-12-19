# Sounds, diagnostics and updates

## Sound library

The Sounds dialog provides built-in short and long beeps and imports WAV or MP3 files into `~/.playoff_assets/sounds`. Every event has an independent file, enabled state and 0–100% volume. Test works even when an event is disabled, and multiple files can be imported in one operation.

## Events and playback

Sounds can be assigned to successful or rejected START, countdown expiry, LAPS warning, PROMO, team advance, pair controls and loss or confirmed recovery of GATE and ID1–ID4. Playback runs outside the Tk thread and does not accumulate stale requests while busy. Stop sound cancels current and pending playback but does not block future sounds.

## Debug

`Settings → Debug` shows available COM ports, gate port and baud rate, reader state, every panel ID, errors, queues and event history. `Verify USB (PING)` safely probes open devices without starting a race. When reporting a problem, include relevant events, application version, active mode and device ID; do not share API keys or other credentials.

## Automatic update

The startup check runs in the background and remains silent when no newer version exists or the network is unavailable. A manual check displays the result. Before updating, Playoff shows the new and current version and notes from the manifest.

The updater accepts only the exact official HTTPS release URL, a positive size and a 64-character SHA-256. It downloads to a `.part` file, verifies size and digest, and only then launches the installer. The window shows phase, progress, byte counts, percentage and events; after failure it offers retry or return to the original application. Since version 1.0.45, that return also starts with independent Tcl/Tk data.

## When an update fails

Check connectivity, open the latest [Release](https://github.com/pihrt-com/playoff/releases/latest) and download Setup manually. HTTP 404 usually indicates a mismatch between tag and filename; an integrity error means the size or SHA-256 differs and the installer is not launched. The updater removes its partial `.part` file after failure or cancellation.
