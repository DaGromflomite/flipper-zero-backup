# Flipper Zero — SD Card Backup

A folder-organized backup of a Flipper Zero microSD card (Momentum firmware).
Everything here is shareable library content: SubGHz signal libraries, the
infrared remote database, BadUSB payloads, NFC "fun tag" collections, LF-RFID
assets, apps and assets, animations, and music.

## Layout (by folder)

| Folder | Contents |
|---|---|
| `subghz/` | Sub-GHz captures, brute-force sets, remote maps, playlists |
| `infrared/` | Infrared remote database + universal remotes |
| `nfc/` | NFC collections (Amiibo, fun URL tags) + dictionaries |
| `lfrfid/` | LF-RFID assets |
| `badusb/` | BadUSB / Ducky payloads |
| `apps/`, `apps_assets/`, `apps_manifests/` | Installed apps and their assets |
| `dolphin/`, `asset_packs/`, `wallpapers/` | Animations / theming |
| `music_player/`, `wav_player/`, `pocsag/`, `*_fuzzer/`, `picopass_bin/`, `System/` | Misc app data |

## What is intentionally NOT here

Personal and secret material has been **deliberately excluded** and must never
be committed:

- `apps_data/` — per-app runtime state, logs, and secrets (TOTP seeds,
  captive-portal/WiFi logs, cracked keys, etc.)
- `.int/` — device-internal settings and Bluetooth keys
- `u2f/` — U2F hardware-token private keys
- `update/` — firmware update packages
- Any personal access-card dumps (ID badges, RFID/NFC/PicoPass saves),
  dated captures, and files over GitHub's 100 MB limit

See `.gitignore` — it blocks these paths so a future re-sync of the card can't
accidentally publish them.

---
*Backup assembled and audited with the help of Claude (Anthropic).*
