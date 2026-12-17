# User manual — LoraSenderAysafi

> 🇪🇸 Spanish original: [user manual.md](user%20manual.md)

Guide for field technicians: installation, initial configuration and day-to-day administration of the unit (vehicle gate and pedestrian door control).

## 1. What is in the unit

- TTGO/Heltec LoRa32 V2.0 board with a built-in OLED display.
- SD module to store the tag whitelist and the event log.
- RFID/NFC reader connected over a serial port (USB or UART).
- Two output relays: **PORTON** (vehicle gate) and **PUERTA** (pedestrian door).
- Three button inputs: open gate, open door, emergency stop.

## 2. Power-up and display

At power-up, the OLED display shows, in order:

1. `LoRa Sender <unit unique ID>` — the unique ID (derived from the chip's MAC) identifies this unit on the LoRa/MQTT network. Write it down; you will need it to configure the remote receiver.
2. SD status (`SDCard PASS/FAIL` and size). **If it fails, the unit restarts by itself** — check that the SD card is properly inserted and formatted (FAT32).
3. `Tags Loaded <n>` or `No Tags` — how many credentials it loaded from `tags.txt`.
4. WiFi status (`IP: x.x.x.x` or `WiFi Connect Fail`).
5. LoRa status (`LoRa Pass`/`LoRa Fail`). If it fails, the unit waits and restarts automatically.
6. `LoraSend Ready` — the unit is now operational.

During normal operation, the display shows the latest event (tag read, remote actuation, etc.).

## 3. Managing the tag whitelist

There are two ways to manage the whitelist: the **captive portal** (real time, recommended) or editing the `tags.txt` file on the SD card by hand.

### 3.1 Captive portal (real-time add/remove)

1. On the unit, **hold the emergency stop button (IN3) for 5 seconds**. The display will show "Portal de administracion" with the SSID and password of the WiFi network the unit has just brought up.
2. From your phone or laptop, connect to that WiFi network (SSID `AYSAFI-Portal-XXXX`, password shown on screen).
3. The operating system should open the administration page (captive portal) automatically. If it does not, go to `http://192.168.4.1/` in the browser.
4. The page shows the list of registered tags:
   - **Add**: fill in "Tag ID" (swipe it on the reader to see it in the serial log, or ask the card supplier) and "Apartment / name", and press Add.
   - **Delete**: press the "Delete" button next to the corresponding tag.
5. Press "View access log" to see the history of reads (granted and denied) with date/time. From there you can also press "Download CSV" to save the full log to your phone/laptop.
6. When you are done, **hold IN3 for 5 seconds again** to close the portal so that the unit resumes normal operation (LoRa/MQTT/OTA).

Changes take effect immediately, without restarting the unit.

> While the portal is active, the unit keeps working normally over LoRa and MQTT (service is not interrupted).

### 3.2 Advanced configuration (WiFi network and administrator password)

From the portal's main page, press "Advanced configuration". It asks for a username and password **different** from the portal's WiFi ones:

- Username: `admin`
- Password: the one you have set or, by default, `admin` + the last 6 characters of the unit's unique ID (the same ID shown on screen at power-up).

On that page you can change:

- **Router WiFi network** (SSID and password) that the unit connects to for MQTT and OTA updates.
- **Administrator password** of the portal itself (leave the field blank to keep it).

> **Important**: these changes are not applied live. After saving, press "Restart unit" (on the same page or on the confirmation page) so that the unit boots again with the new configuration. If you change the router SSID/password and they are wrong, the unit keeps working locally (LoRa/buttons) but without WiFi until you correct the data from the portal.

### 3.3 Manual editing of `tags.txt` (no-connectivity alternative)

> Only needed if you cannot use the captive portal (for example, with no phone at hand). The file format is managed automatically when you use the portal; edit it by hand only if essential.

#### `tags.txt` file format

Location: root of the SD card, file `/tags.txt`. One credential per line, three comma-separated fields:

```
<TAG_ID>,<APARTMENT_OR_NAME>,<DATE>
```

Example:

```
04A3B2C1,Apto 101,01/09/2026
80AA8B91,Apto 204,05/09/2026
1F2E3D4C,Visitante Juan Perez,09/09/2026
```

- **`TAG_ID`**: the identifier the RFID/NFC reader prints on the serial port when the card/key fob is swiped (also visible in the log if you connect over USB to a PC with a serial monitor at 9600 baud).
- **`APARTMENT_OR_NAME`**: free text, used only to identify the owner in logs and MQTT — it cannot contain commas.
- **`DATE`**: free text (not validated nor used to expire access automatically); useful to record when it was added.
- Maximum **150 tags** per unit (`maxTags`). If you need more, the firmware must be extended (contact technical support).

### 3.4 How to add or remove a tag manually (SD)

1. **Power the unit off** or wait until it is not in use (avoid removing the SD card with the unit powered).
2. Remove the SD card and insert it into a computer.
3. Open `tags.txt` with a plain text editor (Notepad, VS Code, etc. — **not** Word).
4. To **add**: append a new line at the end using the format above.
   To **remove**: delete the whole line of the corresponding tag.
5. Save the file as plain text (UTF-8, without renaming it).
6. Put the SD card back into the unit and power it on/restart it. The display will show `Tags Loaded <n>` with the new total.

> The change only applies after a restart (tags are loaded once at boot, inside `setup()`).

### 3.5 Checking that a tag was accepted

- When the tag is swiped, if it is on the whitelist the unit drives the corresponding relay, publishes the event over MQTT on `aysafi/mqtt/loraSender/Monjitas1/Tags` and records it as `GRANTED` in the access log (visible from the captive portal, `/log`).
- If the tag is not on the list, it is recorded as `DENIED` in the same log (with the ID read), even though there is no physical action or audible warning.

## 4. Manual operation (physical buttons)

| Button | Pin | Function |
|---|---|---|
| Open vehicle gate | `IN1` | Drives the `PORTON` relay |
| Open pedestrian door | `IN2` | Drives the `PUERTA` relay |
| Emergency stop (short press) | `IN3` | Cuts the actuation in progress |
| Open/close captive portal (hold 5 s) | `IN3` | See section 3.1 |

Buttons are read by interrupt with software debouncing (~2 s between reads).

## 5. Remote operation and monitoring (MQTT)

An operator with access to the MQTT broker (`emqx.aysafi.com`) can:

- Publish `"vehicular"` or `"peatonal"` on `/aysafi/mqtt/loraSender/Monjitas1/accionamientos` to open the gate or the door remotely.
- Publish `"1"` on `/aysafi/mqtt/loraSender/Monjitas1/reset` to restart the unit remotely.
- Subscribe to `aysafi/esp32Lora/Monjitas/Sender` to confirm that the unit is still online (periodic heartbeat).

> The current broker does not require a username/password — anyone with access to that network can actuate the gate. Restrict network access to the broker until authentication is implemented (see README, Roadmap section).

## 6. Firmware update (OTA)

The unit checks for a new firmware version automatically:

- At power-up (inside `setup()`).
- Every 30 minutes, because the unit restarts itself periodically.

No action from the field technician is required: if the development team published a new version (see README, "Firmware release system" section), the unit downloads it, verifies its integrity and restarts by itself with the new firmware — **it must be connected to the configured WiFi network** to be able to update.

During the update, the display shows a progress bar ("Actualizando... NN%"). Do not disconnect power during this process.

## 7. Network and board configuration (requires re-flashing)

The **router WiFi network** and the **administrator password** can now be changed
from the unit (portal → "Advanced configuration", section 3.2).

These other parameters are still fixed in the firmware and **cannot be changed
from the unit**; they require rebuilding and re-flashing (technical
support/development):

- MQTT broker and port.
- LoRa frequency band (433/868/915 MHz) — it must match the paired receiver unit.
- Board variant (V1.0/V1.2/V1.6/V2.0).

The factory WiFi SSID/password is injected at build time from environment
variables/secrets (it never goes into the repository); the portal overrides it.

## 8. Troubleshooting

| On-screen symptom | Likely cause | Action |
|---|---|---|
| `SDCard FAIL` (and boot loop) | SD card badly inserted, damaged or not formatted as FAT32 | Re-insert/re-format the SD card; check that `tags.txt` exists |
| `No Tags` | `tags.txt` empty, missing or badly formatted | Check the format (section 3.3) |
| `WiFi Connect Fail` | Network out of range, credentials changed, router down | Check the WiFi signal and the router; the unit keeps working locally (LoRa/buttons) without WiFi, but it will not receive OTA or publish over MQTT |
| `LoRa Fail` (and restart after ~4 min) | Antenna disconnected, damaged LoRa module, wrong band | Check the antenna and the band (433/868/915) against the receiver unit |
| The gate does not open with a known tag | The tag is not in *this* unit's `tags.txt`, or the ID does not match exactly | Confirm the exact ID read on the serial reader and compare it with the file |
