<div align="center">

<br/>
<br/>

<img src="docs/media/logo.png" alt="Soundbox Pro app icon" width="168" />

# Soundbox Pro

### Real-time game mic routing, 48 kHz app audio capture & HD voice mixer

<br/>

[![Latest release](https://img.shields.io/github/v/release/sandip-mods/Soundbox-pro?style=for-the-badge&color=FF7A1A&labelColor=0d1117)](https://github.com/sandip-mods/Soundbox-pro/releases)
[![Android](https://img.shields.io/badge/Android-7.0%2B-34D399?style=for-the-badge&labelColor=0d1117)](#setup)
[![Downloads](https://img.shields.io/github/downloads/sandip-mods/Soundbox-pro/total?style=for-the-badge&color=38BDF8&labelColor=0d1117&cacheSeconds=3600)](https://github.com/sandip-mods/Soundbox-pro/releases)
[![License](https://img.shields.io/github/license/sandip-mods/Soundbox-pro?style=for-the-badge&labelColor=0d1117)](LICENSE)

<br/>

[**Download**](#download) · [**Features**](#features) · [**Engine**](#engine) · [**Setup**](#setup) · [**Update Channel**](#update-channel) · [**Disclaimer**](#disclaimer)

</div>

> [!IMPORTANT]
> Soundbox Pro uses Android root `AudioPolicy` routing to mix soundboard clips, selected app playback, and your physical microphone into game voice chat. Use responsibly and only where permitted. Requires Android 7.0+ (Android 11–16 recommended) and root (`su`).

---

<div align="center">

<img src="docs/media/banner.png" alt="Soundbox Pro" width="100%" />

<h1><a id="features"></a>Features</h1>

<table>
  <tr>
    <td width="50%" valign="top">

#### Real-time Audio Engine
- **Native C++ DSP (`soundbox_dsp.so`)** — strict lock-free SPSC rings (`50/20 ms`) with zero allocations on the audio thread.
- **Native MP3 decoder (`dr_mp3`)** — 48 kHz stereo decode straight into a RAM ring for instant zero-lag clip triggers.
- **Voice-priority sidechain ducking** — smoothly ducks background app audio by `-7.5 dB` when you speak, with `+2.6 dB` speech clarity boost and a `90 Hz` rumble high-pass filter.
- **Transparent `tanh ±29k` limiter** — keeps overlapping peaks crisp with zero clipping or game AGC pumping.

#### Selected App Audio Capture
- **UID loopback mix (`0x3` render + capture)** — pick YouTube Music, Spotify, VLC, Telegram, or any installed app directly from **Add App**.
- **Auto-pause on clip play** — automatically pauses background media the moment a clip starts (`AUDIOFOCUS_GAIN_TRANSIENT` + `0 ms` mix cut), then resumes cleanly after playback.
- **Per-app live toggle** — switch any added app `LIVE` / `OFF` right from the Deck, Mixer, or Floating Menu.

    </td>
    <td width="50%" valign="top">

#### Floating Gaming Menu
- **Gamer Compact (`292 dp` AMOLED)** — built for landscape gaming with locked Signal Orange (`#FF7A1A`) theme sync.
- **Live APP quick-strip** — renders real launcher icons with live ring indicators and one-tap mute/unmute without leaving your game.
- **Live status Mini Bubble** — dynamic status ring (`Red` idle · `Amber` connecting · `Orange` routed · `Green` live mic) with customizable size and opacity.
- **Drag-to-reorder clips** & instant seekbar scrubbing with zero playback toasts.

#### Studio UI & Built-in Updates
- **Liquid Glass Taskbar** — live-tunable blur, tint alpha, rim lens, and capsule scale with automatic AMOLED / Light mode switching.
- **Animated Studio Sliders** — glowing track fill, spring-scaled thumb halo, `dB` + `%` readout badges, and haptic feedback ticks.
- **4-Bus Mixer** — independent `CLIP · APP · MIC · OUT` gain buses with real-time limiter headroom indicator.
- **SHA-256 verified online updater** — checks `update.json` automatically on launch and installs verified APKs cleanly in-app.

    </td>
  </tr>
</table>

</div>

---

<div align="center">

<h1><a id="engine"></a>Signal Architecture</h1>

<img src="docs/media/signal-flow.png" alt="Soundbox Pro 4-bus real-time audio engine" width="100%" />

</div>

---

<div align="center">

<h1><a id="download"></a>Download</h1>

Grab the latest release APK (`~2.83 MB`, `arm64-v8a` + `armeabi-v7a`) from the [**Releases**](https://github.com/sandip-mods/Soundbox-pro/releases) page.

| Build | Version | Size | SHA-256 |
| :--- | :--- | :--- | :--- |
| `SoundboxPro-v2.0.0.apk` | `v2.0.0` (`2`) | `2.83 MB` | `6581d44e…13d76fa72` |

</div>

---

<h1><a id="setup"></a>Setup</h1>

1. Download and install the latest **`SoundboxPro-v*.apk`** from [**Releases**](https://github.com/sandip-mods/Soundbox-pro/releases).
2. Open **Soundbox Pro**, grant **Root (`su`)** access when prompted, and sign in.
3. Grant the required permissions in **Settings → Permissions** (`Microphone`, `Overlay`, `Notifications`, `Audio Files`).
4. Import your audio clips from **Deck → + Import**, and add any music/media app from **Deck → Add App**.
5. Launch the **Floating Menu**, connect routing, and toggle **Live** + your selected app icon inside any game.

---

<h1><a id="update-channel"></a>Update Channel</h1>

Soundbox Pro checks [`update.json`](update.json) automatically at startup and from **Settings → App Updates**.

```json
{
  "versionCode": 2,
  "versionName": "2.0.0",
  "minVersionCode": 2,
  "force": false,
  "apkUrl": "https://github.com/sandip-mods/Soundbox-pro/releases/download/v2.0.0/SoundboxPro-v2.0.0.apk",
  "sha256": "6581d44e36391cf76761f63c74536d73277bbe52be75e50d95f841813d76fa72",
  "sizeBytes": 2969090,
  "releaseDate": "2026-12-29",
  "changelog": [
    "[NEW] Online updater backed by server update.json with SHA-256 verification",
    "[NEW] Floating menu app strip shows live launcher icons & Signal Orange theme",
    "[FIX] Selected app audio captures cleanly at 48 kHz stereo & auto-pauses on clip play",
    "[PERF] Animated Studio Sliders, +2.6 dB voice clarity & smooth app sidechain ducking"
  ]
}
```

---

<h1><a id="disclaimer"></a>Disclaimer</h1>

> [!NOTE]
> This repository hosts **official compiled releases and the `update.json` manifest** for Soundbox Pro. Source code is kept private. Some DRM-protected apps block Android playback capture by policy.

---

<div align="center">

<sub>**Developed by SANDIP MOD'S** · Made for low-latency mobile voice studios</sub>

</div>
