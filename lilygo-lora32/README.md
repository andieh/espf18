# Sensus iPERL Water Meter via wM-Bus in Home Assistant

ESPHome configuration that receives a **Sensus iPERL** water meter over Wireless M-Bus (868 MHz) with a **LilyGO T3 LoRa32 V1.6.1**, decrypts it directly on the ESP32, and delivers the meter reading to Home Assistant.

Status: **working**. Meter reading, decryption, signal strength (RSSI), and the Home Assistant integration are running. The AES key must be requested from the utility beforehand.

---

## Contents

- [Hardware](#hardware)
- [Software](#software)
- [Setup](#setup)
- [Home Assistant Entities](#home-assistant-entities)
- [Deep Sleep](#deep-sleep)
- [Display](#display)

---

## Hardware

| Part | Details |
|---|---|
| Board | LilyGO T3 LoRa32 **V1.6.1** (ESP32, SX1276, 0.96" OLED SSD1306) |
| Radio module | SX1276, **868 MHz variant** (the 433 MHz variant does not work) |
| Antenna | 868 MHz antenna on the board connector |
| Meter | Sensus iPERL with wM-Bus radio, AES-128 encrypted |

### Pinout (T3 V1.6.1)

---

## Software

| Software | Version |
|---|---|
| ESPHome | 2026.10.2 |
| Framework | esp-idf |
| wM-Bus component | [SzczepanLeon/esphome-components](https://github.com/SzczepanLeon/esphome-components) `@main`, reports as `v5.1.7-1.19.0-fe1b1e0` |
| Home Assistant | 2026.11 |

The component consists of `wmbus_common` (wmbusmeters drivers), `wmbus_radio` (the radio chip), and `wmbus_meter` (meter and sensors). The older `version_4` branch with the single `wmbus` component only supports the CC1101 and can't be used here.

Decryption happens **on the ESP32**. Home Assistant receives the finished values over the native ESPHome API - no MQTT needed.

---

## Setup

The meter ID and the AES key are never hardcoded in the yaml - both only ever live in `secrets.yaml` (see the repo root's `secrets.yaml.rename` for the template):

```yaml
iperl_key: "..."        # 32 hex characters from the utility (AES-128 key)
iperl_meter_id: 0x...    # meter ID, see the nameplate/radio telegram
iperl_frame_id: "..."    # same ID, manufacturer prefix + byte-reversed
```

**Deriving `iperl_frame_id`:** Sensus devices transmit with the manufacturer
prefix `ae4c` in the telegram, followed by the meter ID's 4 bytes in
**reverse order**. Take `iperl_meter_id` as 4 hex bytes and reverse their
order, then prepend `ae4c`. Example: meter ID `0x12345678` (bytes `12 34 56
78`) reversed is `78 56 34 12`, so `iperl_frame_id` is `"ae4c78563412"`.

This value is only used to tally "telegrams from our meter" vs. all
received telegrams (the `Telegramme vom Zähler`/`Nicht entschlüsselt`
sensors and the display) via a simple substring search on the raw frame.
**If it's missing or wrong, those counters stay at 0 and telegrams won't be
counted correctly** - the actual meter reading still decodes fine via
`wmbus_meter`, since that uses `iperl_meter_id` and `iperl_key` directly and
doesn't depend on `iperl_frame_id` at all.

---

## Home Assistant Entities

| Entity | Meaning |
|---|---|
| **Stand** (Reading) | Meter reading in m³ (`device_class: water`, `total_increasing`), suitable for the Energy dashboard |
| Max. Durchfluss (Max. Flow) | Flow rate from the meter in m³/h. Marked as an instantaneous value in the telegram; with one telegram per hour this is just a single sample |
| Funksignal (Signal) | Signal strength (RSSI) of the last meter telegram in dBm |
| Telegramme gesamt (Total Telegrams) | All wM-Bus telegrams received since boot (including other devices) |
| Telegramme vom Zähler (Telegrams From Meter) | Of those, from our own meter |
| Nicht entschlüsselt (Not Decoded) | Meter telegrams without a decoded value (hints at a wrong key) |
| Display | Switch for the OLED (only with the display package) |

The "telegram" counters, the last reading, flow and signal strength are stored in flash and survive restarts and deep sleep. After every wake-up the last values are published right away, so the sensors never turn `unknown` in Home Assistant. `Telegramme gesamt` only counts what arrives while the board is awake.

### Evaluating consumption

- **Energy dashboard:** Settings → Dashboards → Energy → Water consumption → "Stand". This gives hourly, daily, and monthly bars.
- **Utility meter helper** with a daily or monthly cycle, e.g. for "water today".
- **No derivative sensor:** with one telegram per hour, a computed rate would jump sharply. If the reading stays the same, Home Assistant doesn't recompute and may show a stale consumption value for hours.

---

## Deep Sleep

The meter transmits about once per hour, so the board sleeps in between (ESP32 in deep sleep, SX1276 in sleep mode, display off).

**Measured schedule** (670 telegrams, 2026-11-15 to 2026-12-15): two interleaved series. One telegram comes exactly every 2 h. The other one, in between, comes 56 s earlier every 2 h and jumps back by about 6.5 min after 8 steps. The gaps therefore alternate between short and long, from 51.5 to 69 min, and the average of 60 min never really occurs.

**Cycle:**

1. After a decoded telegram, wait until Home Assistant is connected (max. 5 min), then 10 s more.
2. Sleep until 5 min (`vorlauf_s`) before the earliest possible next telegram: 2 h minus 60 s after the one *before* the last. If a telegram was missed or the clock was not set yet: 51.5 min after the last one.
3. Wake up and stay awake until the next telegram arrives, however long that takes.

Replaying the measured telegrams gives a median of 6 min awake per telegram, with none missed even if the sleep timer is off by 3 %. Always sleeping the same time (shortest gap minus 5 min) would be 15 min. `Laufzeit` is published right before sleeping, so its history shows the real length of each awake phase. If the board reliably wakes up early enough, `vorlauf_s` can be reduced to `"120"` (about 3 min awake).

**Keeping it awake (OTA updates, logs, display):** turn on `input_boolean.wasserzaehler_wach` in Home Assistant (name in the `wach_helfer` substitution). The board reads it whenever it is awake, so it takes effect after the next wake-up, at most about an hour later. Or press the reset button: the board then stays awake until the next telegram. `just update-active` skips the board while it is asleep and lists it as failed.

After a Home Assistant restart the entities are unavailable until the board wakes up the next time.

---

## Display

The display package `wasserzaehler-display.yaml` shows:

```
58.859 m3
Zaehler 10  ok 10
vor 8s  -64 dBm
Alle 230  vor 3s
OK
```

| Line | Content |
|---|---|
| 1 | Last decoded meter reading |
| 2 | Meter telegrams / of those decoded |
| 3 | Age and RSSI of the last meter telegram |
| 4 | All telegrams and age of the last one |
| 5 | Status: `warte auf Funk` (waiting for radio), `Funk OK, warte` (radio OK, waiting), `OK`, `FEHLER Entschl.` (decode error) |

The display is always off during deep sleep. Ages refer to the current awake phase; until the first telegram line 3 shows `warte auf Zaehler` (waiting for the meter).

**Turning on and off:**

- At runtime: the "Display" switch in Home Assistant, or the BOOT button on the board. The state persists across a restart.
- At compile time: comment out the `display: !include wasserzaehler-display.yaml` line in `wasserzaehler.yaml`.

**Interference:** transmitting to the display over I²C interferes with radio reception. At 50 kHz I²C and a 500 ms update interval, interference bursts of about 217 ms and down to −85 dBm occurred - i.e. nearly half the time. That's why I²C runs at **400 kHz** and the display only updates **every 5 s**. When the display is off, nothing is transmitted at all. An SSD1306 keeps showing its last image without being driven.
