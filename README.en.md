<div align="center">

# loraSenderAysafi

**Vehicle and pedestrian access control with RFID/NFC, LoRa and MQTT for residential buildings, with an admin portal and OTA.**

![ESP32](https://img.shields.io/badge/ESP32-TTGO%20LoRa32-E7352C?logo=espressif&logoColor=white) [![PlatformIO](https://img.shields.io/badge/PlatformIO-Arduino-F5822A?logo=platformio&logoColor=white)](https://platformio.org) ![LoRa](https://img.shields.io/badge/LoRa-915%20MHz-1C9C8C) ![RFID](https://img.shields.io/badge/RFID-NFC-795548) ![MQTT](https://img.shields.io/badge/MQTT-TLS-660066?logo=mqtt&logoColor=white) [![Release](https://img.shields.io/github/v/release/asdrubalfuentes/loraSenderAysafi?label=release)](https://github.com/asdrubalfuentes/loraSenderAysafi/releases/latest)

[🇪🇸 Español](README.md) · 🇬🇧 **English**

</div>

## ✨ Highlights

- **Built for a real building:** reads RFID/NFC tags, drives the vehicle gate and the pedestrian door and relays commands over LoRa to a remote receiver.
- **Live administration:** captive portal to add and remove tags, CSV access log and persistent NVS configuration.
- **Safe release pipeline:** tags on `main` only, semver comparison and SHA-256 verification before flashing.
- **Telemetry and remote control** over MQTT, plus a roadmap to turn it into a multi-building product.

---

## 📘 Technical documentation

ESP32 firmware (TTGO/Heltec LoRa32, **Sender** variant) for vehicle/pedestrian access control at the Monjitas residential building: it reads RFID/NFC tags through a serial reader, drives the gate/door relays, relays commands over LoRa to a remote receiver, publishes telemetry over MQTT and updates itself (OTA) via GitHub Releases.

> Device configuration and whitelist administration manual: see [`user manual.en.md`](user%20manual.en.md).

## Table of contents

- [Architecture](#architecture)
- [Repository structure](#repository-structure)
- [Requirements and local build](#requirements-and-local-build)
- [Hardware configuration (`board_def.h`)](#hardware-configuration-board_defh)
- [Tag administration captive portal](#tag-administration-captive-portal)
- [Firmware release system (OTA via GitHub)](#firmware-release-system-ota-via-github)
- [Required variables/secrets](#required-variablessecrets)
- [MQTT messaging](#mqtt-messaging)
- [Known limitations](#known-limitations)
- [Roadmap: towards an AYSAFI access control product](#roadmap-towards-an-aysafi-access-control-product)

## Architecture

```mermaid
flowchart LR
    RFID["RFID/NFC reader (UART)"] -->|tag id| ESP["ESP32 Sender"]
    ESP -->|drives| PORTON["Gate relay"]
    ESP -->|drives| PUERTA["Pedestrian door relay"]
    ESP <-->|LoRa 915MHz| RECV["Remote ESP32 Receiver"]
    ESP <-->|MQTT| BROKER["emqx.aysafi.com"]
    ESP -->|WiFi HTTPS| GH["GitHub Releases (OTA)"]
    SD["SD card (tags.txt)"] --> ESP
```

- **Tag whitelist**: loaded from `/tags.txt` on the SD card at boot (`loadTagsFromFile`). It is managed live from the [captive portal](#tag-administration-captive-portal) (real-time add/remove) or by editing the file directly (see the user manual).
- **Physical buttons** (`IN1`/`IN2`/`IN3` on the `LORA_V2_0_OLED` variant): direct operation of the gate, the pedestrian door and an emergency stop.
- **LoRa**: relays commands to/from a remote receiver with CRC32 verification.
- **MQTT**: publishes logs, status and read tags; allows remote actuation (`.../accionamientos`) and restart (`.../reset`).
- **Periodic restart**: the unit restarts itself every 30 min (`loop()`), which also serves as a natural trigger to check for OTA updates.

## Repository structure

```
src/
  main.cpp        # setup()/loop(), tag reading, LoRa, MQTT
  board_def.h      # Board selection, pins, credentials (via build_flags), OTA
  access_portal.h  # Captive portal: real-time tag add/remove + access log
  images.h         # OLED bitmaps
lib/               # Vendored forks of LoRa and SSD1306 (do not touch except for a specific bugfix)
test/              # (placeholder, no automated tests yet)
.github/workflows/release.yml   # Build + firmware publishing pipeline
versionControl.py               # Release helper (version bump + tag + push)
```

## Requirements and local build

- [PlatformIO](https://platformio.org/) (CLI or VS Code extension).
- Environment variables with the WiFi credentials (they are not in the repo):

```powershell
$env:WIFI_SSID = "AYSAFI"
$env:WIFI_PASSWORD = "********"
pio run -e ttgo-lora32-v2       # build
pio run -e ttgo-lora32-v2 -t upload   # flash over USB
```

If `WIFI_SSID`/`WIFI_PASSWORD` are not defined, the build fails explicitly (`#error` in `board_def.h`) instead of building with empty or sample credentials.

## Hardware configuration (`board_def.h`)

Select the board variant by enabling **only one** flag:

| Flag | Board |
|---|---|
| `LORA_V1_0_OLED` | TTGO LoRa V1.0 |
| `LORA_V1_2_OLED` | TTGO LoRa V1.2 + DS3231 |
| `LORA_V1_6_OLED` | TTGO LoRa V1.6 + SD |
| `LORA_V2_0_OLED` | TTGO LoRa V2.0 + SD + relays (variant in use) |

`LORA_SENDER` (0 = receiver, 1 = sender) can be overridden via `build_flags` (`-D LORA_SENDER=0`), although today `platformio.ini` only defines the *sender* environment.

`LORA_PERIOD` sets the regional LoRa band (`433`/`868`/`915` MHz) — it must match the receiver's.

## Tag administration captive portal

`src/access_portal.h` implements a captive portal (SoftAP + DNS + web
server) to manage the whitelist **in real time**, without removing the SD card:

- **Activation**: holding `IN3` (emergency stop) for 5 s toggles
  the portal on/off. The unit switches to `WIFI_MODE_APSTA`, so it keeps its
  normal connection (MQTT/OTA) while the portal is active.
- **SSID/password**: derived from the unit's unique ID (`AYSAFI-Portal-XXXX` /
  `aysafiXXXXXX`) and shown on the OLED when activated — there are no fixed credentials
  in the repo.
- **Automatic detection**: answers the captive-portal probe endpoints
  of Android/iOS/Windows (`/generate_204`, `/hotspot-detect.html`, `/ncsi.txt`,
  etc.) so that the phone/laptop opens the login page by itself, just like a
  public hotspot.
- **Routes**: `/` (list + add), `/add` (POST), `/delete` (POST), `/log`
  (access history), `/log.csv` (log download), `/config` (router WiFi network
  + administrator password, protected with HTTP Basic Auth
  independent of the AP password), `/config/save` (POST) and `/reboot` (POST).
- **Access log**: every tag read (authorised or not) is recorded in
  `/access_log.csv` (`date,id,apartment,GRANTED|DENIED`), visible from
  `/log` and downloadable at `/log.csv`. It is trimmed automatically after ~500
  lines.
- **Persistent configuration (NVS)**: `src/runtime_config.h` stores in NVS
  (Preferences) the router SSID/password and the administrator password,
  with the `build_flags` (`WIFI_SSID`/`WIFI_PASSWORD`) as factory values.
  Changing them from `/config` **requires restarting the unit** ("Restart
  unit" button on the same page) for them to take effect.

## Firmware release system (OTA via GitHub)

End-to-end flow, from a code change to the unit in the field:

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant GH as GitHub (main + Releases)
    participant CI as GitHub Actions
    participant Dev32 as ESP32 in the field

    Dev->>GH: PR reviewed and merged into main
    Dev->>GH: python versionControl.py (bump + tag vX.Y.Z + push)
    GH->>CI: triggers release.yml (tag on main)
    CI->>CI: pio run (with WIFI_SSID/WIFI_PASSWORD secrets)
    CI->>CI: sha256(firmware.bin)
    CI->>GH: publishes "latest" Release (firmware.bin, version.txt, firmware.sha256)
    Dev32->>Dev32: every 30 min (or at boot) calls chequearActualizaciones()
    Dev32->>GH: GET version.txt
    Dev32->>GH: GET firmware.bin + firmware.sha256 (if version.txt > currentVersion)
    Dev32->>Dev32: verifies SHA256, flashes, ESP.restart()
```

Key points:

- **"Approved" = a manual tag by the maintainer.** The [`release.yml`](.github/workflows/release.yml) workflow only runs on `vX.Y.Z` tags, and it also checks that the tag is an ancestor of `main` (it rejects tags created from unmerged branches).
- **Stable publishing**: assets are served from `releases/latest/download/...`, a URL that GitHub always keeps pointing to the latest release — the firmware does not need to know the version number in advance.
- **Integrity check**: the device downloads `firmware.sha256` and computes the binary's SHA-256 while writing it to flash; if it does not match, it aborts without restarting.
- **Semantic version comparison** (numeric `MAJOR.MINOR.PATCH`), not string comparison.
- Publishing a new release: `python versionControl.py --part patch|minor|major` from `main`, clean and up to date.

## Required variables/secrets

| Name | Where it is defined | Use |
|---|---|---|
| `WIFI_SSID` | Local env var / GitHub Actions secret | The building's WiFi network |
| `WIFI_PASSWORD` | Local env var / GitHub Actions secret | That network's password |
| `FW_VERSION_OVERRIDE` | Only defined by CI (`release.yml`) | Embedded version = published tag |

Real values of these variables must **never** be committed (check `git diff` before a `git add -A`).

## MQTT messaging

Broker: `emqx.aysafi.com:1883` (currently without TLS or authentication — see Roadmap).

| Topic | Direction | Purpose |
|---|---|---|
| `/aysafi/mqtt/loraSender/Monjitas1/reset` | subscribe | `payload == "1"` → `esp_restart()` |
| `/aysafi/mqtt/loraSender/Monjitas1/accionamientos` | subscribe | `"vehicular"` / `"peatonal"` → drives a relay |
| `aysafi/mqtt/loraSender/Monjitas1/Tags` | publish | tag read + apartment + date |
| `aysafi/esp32Lora/Monjitas/Sender` | publish | heartbeat (`act-<seconds>s`) every loop cycle |
| `aysafi/mqtt/Monjitas/Sender` | publish | restart notice |
| `/aysafi/monjitas1/sender/logs` | publish | `logMessage()` (also writes to `log.txt` on the SD card) |

## Known limitations

- MQTT without username/password or TLS: anyone with access to the network/broker can read logs or **actuate the gate**.
- The captive portal uses a WPA2 password derived from the unit ID (not configurable) for the AP; the `/config` section (WiFi network and administrator password) requires a second, separate (admin) password, also derived by default from the unit ID until it is changed.
- OTA: the binary is downloaded with `HTTPClient` without pinning an explicit CA (it relies on the Arduino-ESP32 core's default validation); there is no cryptographic firmware signature, only an integrity check (SHA-256), not authenticity.
- `test/` does not contain automated tests yet.
- The access log lives only on the local SD card (`/access_log.csv`), with no central backup/consolidation.

## Roadmap: towards an AYSAFI access control product

Ideas ordered from highest to lowest priority to evolve this from "one-off firmware for Monjitas" into a **reusable access control product** for any residential building:

1. **Multi-tenant by configuration, not by compilation.** Today `idSlave`, MQTT topics and URLs depend on compile-time constants (`"Monjitas1"`). Move them to a configuration file on SD/NVS (`condominio.json`: site name, MQTT topics, node IDs) so that **a single binary** serves every building.
2. **Harden the existing captive portal**: today knowing the password (visible on the OLED) is enough to manage tags; add user/role login, session expiry and HTTPS (self-signed certificate) before exposing it on unsupervised sites.
3. **Centralised (multi-building) backend**: a service (Aysafi Cloud) that:
   - Syncs the whitelist to every node in a building (adds/removes propagate by themselves, no need to touch the SD card on each unit).
   - Centralises actuation logs and events (real auditing; today it is only local plain text).
   - Exposes an app/dashboard for building administrators (residents, visitors, allowed schedules).
4. **Messaging security**: MQTT with TLS + per-device username/password (or per-node certificates), and broker ACLs so that a node cannot publish/subscribe to another building's topics.
5. **Firmware signing**: in addition to the SHA-256 checksum already implemented, sign releases (ed25519/RSA) and verify the signature on the device before flashing — so that a compromise of the repo/CI is not enough to inject malicious firmware in the field.
6. **Additional identification methods**: besides RFID/NFC, support temporary QR codes for visitors, PIN via mobile app, or licence plates via camera — reusing the same "actuation" bus already used by LoRa/MQTT.
7. **Event log with evidence**: associate each actuation with a photo/snapshot (if a camera is added) and upload it to the backend, useful for security incidents in the building.
8. **Cloud-less failover mode**: if WiFi/Internet goes down, the local whitelist on SD/NVS must keep working (it already does), but events should also be queued locally to sync them when connectivity returns.
9. **Fleet management**: a dashboard showing, per building, which nodes run which firmware version, allowing progressive (canary) releases before a full rollout, instead of "everyone updates as soon as there is a `latest`".
10. **Automated tests** (`test/`): at least unit tests of the `tags.txt` parser, the semver comparison and the checksum verification, so that security bugs do not regress when touching the OTA.

---

## 👤 Author

**Asdrúbal José Fuentes** — founder of **[AYSAFI · Engineering & Technology](https://aysafi.com)**, Coquimbo, Chile.

End-to-end engineering: electronic design, embedded firmware, industrial communications (Modbus, LoRa, MQTT) and web software for automation, telemetry and IoT. Technology built outside the big capital cities, with a focus on efficient and sustainable solutions.

📧 [asdrubal@aysafi.com](mailto:asdrubal@aysafi.com) · 🌐 [aysafi.com](https://aysafi.com) · 🗂️ [More projects](https://github.com/asdrubalfuentes)

> Need something similar for your plant, building or project? Get in touch.

<p align="center"><a href="https://aysafi.com"><img src="https://raw.githubusercontent.com/asdrubalfuentes/miHMI/main/assets/logos/src/LOGO%20AYSAFI%20-%20Horizontal.svg" alt="AYSAFI · Ingeniería y Tecnología" width="220"></a></p>
