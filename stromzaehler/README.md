# stromzaehler

Reads the grid meter (EMH, current transformers 150/5 A, **factor 30**) via
its optical interface. Ticket SH-53.

- **Board:** M5Stack ATOM Lite (ESP32-PICO-D4), board `m5stack-atom`, esp-idf
- **Read head:** wispr ws-ir-uart (IR, TTL UART, 3-5 V), sticks magnetically on the meter
- **Protocol:** SML push, 9600 baud, 8N1, ESPHome component `sml`
- **Status:** testing, not yet in `devices.status`

## Wiring

Pin header on the bottom of the ATOM Lite (labels printed next to the holes):
`3V3 G22 G19 G23 G33` on one side, `G21 G25 5V GND` on the other.

| Head wire | Head pin | ATOM Lite |
|---|---|---|
| red | VCC | 3V3 |
| black | GND | GND |
| white | TX | G22 (ESP RX) |
| brown | RX | G19 (ESP TX) |

- Always 3V3, never 5V: the head's TX output follows its supply voltage.
- No data at all: swap `rx_pin` and `tx_pin` in the substitutions.
- Built-in: LED SK6812 on G27 (flashes white for every valid telegram),
  button G39 (IR LED of the head on while held, see below), IR LED G12
  (unused). Grove port G26/G32 stays free.

## Values

| Entity | OBIS | Note |
|---|---|---|
| Bezug | 1-0:1.8.0 | kWh, already x 30 |
| Einspeisung | 1-0:2.8.0 | kWh, already x 30 |
| Leistung | 1-0:16.7.0 | W, already x 30, negative = feed-in, only with full data set |

The `sml` component does **not** apply the SML scaler; the factors are the
substitutions `energy_multiply` (0.003 = 0.0001 kWh x 30) and
`power_multiply` (30), both confirmed against the display on 2026-12-22
with the full data set (`InF` = `ON`).

## First start

1. Flash via USB: `just flash stromzaehler/stromzaehler.yaml /dev/ttyUSB0`
   (if the port is missing: `ls /dev/ttyUSB* /dev/ttyACM*`).
2. Before going to the meter: press "Kopf-Test" in HA. The head's IR LED
   is on for 10 s, visible only through a phone camera (front camera works
   best). Held against white paper or a mirror, the log shows the
   reflection as "<<<" lines: wiring and both directions are fine.
   Never press it while the head sits on the meter.
3. Put the head on the meter's optical interface, cable pointing down.
   The LED flashes once per telegram (every 1-4 s). No flashing: turn the
   head slightly, then swap RX/TX.
4. `just logs stromzaehler/stromzaehler.yaml` shows "OBIS info" with all
   codes and raw hex values per telegram.
5. Compare: display 1.8.0 x 30 = "Bezug", display P x 30 = "Leistung".
   Adjust the multiply substitutions if needed.
6. Then set `logger: level: INFO`, remove `uart: debug:` and the
   "Kopf-Test" button, add the config to `devices.status`.

## PIN entry with the button

While the button on top of the ATOM Lite is held, the head's IR LED is on
and the built-in LED is blue; released, both are off. So the button
replaces the flashlight on the meter's optical key: short press = one
flash, hold 5 s for `InF` = `ON`. Technically the UART TX line is inverted
while held (idle level low = LED on), no data is sent.

Only works if the meter's optical key is the eye under the head; if
nothing happens on the display, use the flashlight. Before the first try,
check through a phone camera that the head's LED lights up while the
button is held.

## Lessons learned

- Without PIN entry and menu `InF` = `ON` the meter only sends the reduced
  data set: energy in whole kWh, no power.
