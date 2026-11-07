# Status

Last updated 2026-11-06. Feature-by-feature port status lives in `FEATURES.md`.

## Running it

```sh
target/release/glowden          # UI; starts the service if it isn't running (and restarts it if it dies)
target/release/glowdend             # service on its own (log: ~/.local/state/glowden/glowdend.log)
target/release/glowdenctl list         # CLI: devices and features (GLOWDEN_DEBUG=1 prints every frame)
```

Device access comes from `packaging/udev/70-glowden.rules` (installed on this machine).
`packaging/arch/PKGBUILD` (built with `makepkg`) and `packaging/deb/build.sh` (Ubuntu 22.04
container → `dist/glowden_<version>_amd64.deb`) install the app, the CLI, the service, the
helpers, the rule, a systemd user unit and a desktop entry. Fresh installs of both
packages were tested on 2026-11-06 in clean Ubuntu 22.04 and Arch containers with a virtual
display: the app opens and starts the service, the built-in source and a definition install
work, and the public Blue VO!CE plugin matches its checksum and answers. That test found the
Arch package missing libayatana-appindicator, which the app needs to start.

## Layout

| Path | What |
|---|---|
| `crates/hidpp` | HID++ 2.0 over hidraw, centurion headset transport, decoded device features |
| `crates/lighting` | Key layout, per-key streaming engine, host effects, audio analyzer, key input |
| `crates/daemon` | `glowdend`: device workers, persistent config, socket API |
| `crates/cli` | `glowdenctl` command-line tool and experiments |
| `crates/sampler` | `glowden-sampler`: ScreenCast portal + PipeWire video → color grid for the screen sampler effect |
| `app` | Tauri + Svelte UI, a client of `glowdend` |
| `packaging` | udev rule, systemd unit, Arch package |

## Verified on your hardware

- Discovery of all four devices; G522 through its dongle's bridge (when the headset is on).
- Lighting: fixed/breathing/cycle on mic, keyboard and mouse; keyboard per-key frames;
  host effects (wave ~10 fps full-board, pulse ~24 fps); keyboard firmware ripple.
- Brightness on mic (0–255) and keyboard (0–100).
- Mouse DPI and report rate (read; write-back of current values).
- Service: saves settings, applies them on connect, single instance, survives the UI closing.
- G522 switched off behind its dongle: listed as off, at service start and when switched off
  while running.
- Package upgrade (0.2.0 → 0.2.2): the post-upgrade hook restarted the running glowdend.

## Built but not verified

- Audio visualizer effect (capture stream verified; no audio was playing to see bars).
- Mic mute; mouse live effects and the order of its 8 zones on the photo.
- Mouse DPI up/down/shift buttons (button spy `0x8110`).
- Sensitivity UI (backend verified via the socket, UI not opened).

## Known issues

- An app build from before the zombie-reaping fix leaves a `<defunct>` glowdend entry until
  that app window closes. Harmless.
- **Blue VO!CE input arrives ~16 dB short (open, 2026-11-07).** With Blue VO!CE on, the raw
  `Yeti GX Mono` PipeWire source sat at 53% (route `channelVolumes` 0.151 = hardware −12 dB ×
  soft 0.60) while `Yeti GX (Blue VO!CE)` showed 100%, so the processed mic read "low" in
  youtuberr even after the preset's AGC/comp/limiter boosts. Findings so far:
  - A `pactl subscribe` watcher caught one drop 100% → 53% at the instant **plasmashell's
    audio plasmoid** (`org.kde.plasma-pa`) opened its 6 level-meter streams, i.e. when the
    popup opened. The plasmoid had shown 100% just before; it looks like plasma-pa writing a
    stale slider value back, possibly a recycled row after the Blue VO!CE node appeared and
    reordered the device list. One event only, not reproduced yet.
  - Ruled out by test: glowdend/plugin code (no volume writes anywhere), `mic::set_gain`
    (changing HID gain leaves the route volume alone), and the `on_enable` request
    `8370:3:0005070000ae000002` (replayed by hand, volume stayed 100%).
  - Unexplained coincidence: soft volume 0.6015 ≈ the Boom presets' `inputGain` 0.6.
  - Next: watcher on (`pactl subscribe`, log `pactl get-source-volume` on each source
    event), then separately (a) toggle Blue VO!CE off/on with the plasmoid closed and
    (b) open the plasmoid. If (b) alone reproduces it, it's a plasma-pa bug; consider
    having glowdend pin the raw source at 100% while Blue VO!CE is active (G HUB owns
    level through `inputGain` → HID gain, the OS slider should be neutral).
  - Also seen: Yeti HID gain read `1` once right after enabling (expected 60 from
    `inputGain`); next read was 61. Check whether enable races the gain write.

## Device pictures

Keyboard, mic and headset pictures are read in place from the user's G HUB folders
(`assets.rs`); the G502 X PLUS ones are encrypted, so its definition points at Logitech's
public product photo, downloaded on first use into `~/.cache/glowden/photos`. Neither is
copied into this repo.

## Device sources and plugins

Definitions and plugins live in the glowden-devices repo and reach GlowDen as a device
source (`sources.rs`): `index.json` plus flat files, from a URL or a local folder. The
built-in source URL (`sources::DEFAULT_SOURCE`) points at
github.com/larryGF/glowden-devices (public; v0.2.0 is the latest release). This machine
also has a local build of glowden-devices (`dist/`) added as a second source. Blue
VO!CE runs in that repo's `blue-voice` plugin (JSON lines over stdin/stdout); verified here
end to end (virtual mic up, levels flowing, pictures and layouts read in place).
