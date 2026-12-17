# iKinPod
A lightweight local &amp; self-hosted audio/podcast player for jailbroken Kindles (K1–modern Bluetooth models). Supports offline playback, Wi-Fi/USBNet streaming, MP3, AAC, WAV, and ultra-low-power PCM.

# iKinPod

A lightweight local and self-hosted audio and podcast player for jailbroken Amazon Kindles.

iKinPod supports offline playback from internal storage as well as streaming from a self-hosted server over Wi-Fi or USBNet. It includes native support for uncompressed PCM and WAV playback to minimize CPU usage and maximize battery life on low-power e-ink hardware.

## Features

- **Home Screen Shortcut:** Launches directly from the Kindle Home library grid with a single tap (in addition to KUAL menu integration).
- **Offline Local Playback:** Play audio files directly from `/mnt/us/music/` or `/mnt/us/podcasts/` with no network or server required.
- **Battery-Saving PCM/WAV Playback:** Streams uncompressed PCM and WAV straight to the Kindle's ALSA/PulseAudio hardware buffer with near-zero CPU decode overhead.
- **Self-Hosted Streaming & USBNet:** Stream over local Wi-Fi (HTTP) or tether non-Wi-Fi Kindles (such as the K2/K2i) over USBNet (`192.168.2.1`) without using up internal flash storage.
- **Multi-Format Support:** Native playback for MP3, AAC (MP4/M4A), WAV, and raw PCM, plus server-side transcoding for FLAC, OGG, and Opus.
- **Cross-Generation Support:** Targets legacy `2.x` firmware (`armel`), early touch `5.3.x` firmware (`armel`), and modern `5.16+` firmware (`armhf`).
- **Modern Packaging:** Distributed as a drag-and-drop KUAL extension and KPM / KindleForge package (no MRPI required).

## Device Compatibility

### Verified and Tested Hardware
- **Kindle 2 International (`K2I` — Serial prefix `B003`):** Built-in speakers and 3.5mm jack. Supports local playback and USBNet streaming.
- **Kindle Touch (`K4T` / `KT` — Serial prefixes `B00F`–`B011`):** Built-in speakers and 3.5mm jack. Supports local playback, Wi-Fi (`802.11b/g/n` 2.4 GHz), and USBNet.
- **Kindle Basic 11th Gen, 2024 (`KT6` — Serial prefix `G092...`):** Bluetooth audio output only. Supports local playback, Wi-Fi (2.4/5 GHz), and USBNet.

### Supported and Planned (Compatible Architecture)
These models share the same OS and audio hardware stack as the verified test devices above:
- **Kindle 2 US (`K2` — `B002`):** Speakers and 3.5mm jack; local playback and USBNet streaming.
- **Kindle Keyboard 3rd Gen (`K3` — `B006`, `B008`, `B00A`) & Kindle DX (`DX` — `B004`, `B005`, `B009`):** Speakers and 3.5mm jack (`K3` supports Wi-Fi; `DX` uses local storage and USBNet).
- **Modern Jailbreakable Bluetooth Kindles (2016–2026, up to Firmware `5.19.6`):** Kindle Basic (8th–11th Gen), Kindle Paperwhite (4th–6th / 10th–12th Gen), Kindle Oasis (1st–3rd / 8th–10th Gen), Kindle Colorsoft (1st Gen), and Kindle Scribe (2022 & 2024). Requires Bluetooth headphones or speakers.
- **Kindle 1st Gen (`K1` — `B001`, `B101`):** *Planned / Pending Hardware.* Has speakers and a 3.5mm jack, but requires USBNet alongside a 5V barrel-jack charger because its Mini-USB port does not charge the battery.

### Unsupported Devices

**1. No Audio Hardware (2011–2015)**
These models lack speakers, 3.5mm headphone jacks, and Bluetooth:
- **Kindle 4 Non-Touch (`K4` / `K4S` / `K4B`):** `B00E`, `B023`, `9023`
- **Kindle Paperwhite 1 (`PW1`):** `B024`, `B01B`, `B020`, `B01C`, `B01D`, `B01F`
- **Kindle Paperwhite 2 (`PW2`):** `B0D4`–`B0D8`, `B05A`, `B0F2`, `B017`, `B05F`–`B062`, and `90xx` equivalents
- **Kindle Basic 7th Gen (`KT2`):** `B0C6`, `90C6`, `B0DD`, `90DD`
- **Kindle Voyage (`KV`):** `B013`, `9013`, `B02A`, `B052`–`B054`, `9052`–`9054`
- **Kindle Paperwhite 3 (`PW3`):** `G090G1`–`G090G7`, `G090KB`–`G090KG`, `G090LK`, `G090LL`

**2. Unjailbroken Firmware / Newest Hardware**
- Any Kindle running firmware `5.20.1` or newer.
- Unjailbroken 2026+ releases without a public jailbreak.

## Supported Audio Formats

- **PCM (`.pcm`):** Longest battery life; streams directly to hardware with zero CPU decode overhead.
- **WAV (`.wav`):** Uncompressed PCM with RIFF headers for plug-and-play `aplay` and GStreamer playback with minimal CPU load.
- **MP3 (`.mp3`):** Compact file size for local storage and wireless streaming.
- **AAC (`.mp4`, `.m4a`, `.aac`):** Efficient compression for long audiobooks and podcasts.
- **FLAC, OGG, Opus:** Supported via the self-hosted server, which transcodes them on the fly to WAV/PCM or MP3.

## Prerequisites and Installation

1. A jailbroken Kindle from the supported list above.
2. **Modern and Touch Models (`K4T` – `KT6`):**
   - Requires KUAL (or PEKI / KUAL coplate on firmware `5.12+`).
   - **Manual Install:** Copy the `ikinpod` folder directly into `/mnt/us/extensions/` over USB.
   - **Package Manager Install:** Install via KindleForge or `;kpm install ikinpod`.
3. **Legacy Models (`K2` / `K2I` / `K3`):**
   - Requires KUAL (KDK 1.0) or Launchpad for running extensions on `2.x`/`3.x` firmware.
4. **Local Audio Files:** Copy `.mp3`, `.m4a`/`.mp4`, `.wav`, or `.pcm` files to `/mnt/us/music/` or `/mnt/us/podcasts/` over USB.
5. *(Optional)* USBNet for USB-tethered streaming on `K2`/`K2I`, or a local PC/Raspberry Pi running the iKinPod server.

## Networking Notes

- **Legacy Wi-Fi (`K4T` / `K3`):** The Kindle Touch uses a 2.4 GHz `802.11b/g/n` radio with WPA2-PSK security. Ensure your router or mesh network has 2.4 GHz and WPA2 compatibility enabled (5 GHz-only and WPA3-only networks are unsupported).
- **USBNet Tethering (`K2` / `K2I` / `K1`):** Connect via USBNet and point iKinPod to your host machine's subnet IP (default `192.168.2.1`) over plain HTTP to avoid legacy TLS certificate issues and reduce CPU overhead.
