# Smart Cooler

> Smart Cooler is the original ESP32-C3-DevKitM-1 build of [cooler-monitor](https://github.com/jcamm3/cooler-monitor), kept as its own device. It started as a copy of cooler-monitor at v1.4.0, the last ESP32-C3 version. cooler-monitor carries on with the XIAO ESP32-C6 build. Both can run on the same Home Assistant.

Controls the temperature in a cold storage room with a heater (an AC unit) and external fans. Three DS18B20 probes (room, fins, outside) drive the control logic, with freeze recovery, a manual deadband, an OLED status display and an RGB status LED.

**Version 1.8.0** · [Changelog](CHANGELOG.md) · Requires ESPHome 2026.9 or newer · In development: runs on one Home Assistant until it moves to its permanent one.

## Features

- **3× DS18B20** Dallas 1-Wire digital temperature sensors (Room, Fins, Outside)
- **SSD1306 OLED** 128×64 display with 8 rotating status pages
- **SNTP** time sync (America/New_York)
- **Built-in web interface** (v3) with grouped, sortable controls
- **Home Assistant API** integration with encrypted connection
- **Heater + External Fan** relay control with interlock
- **Freeze Recovery** mode — pauses cooling when fins ≤ 32 °F until fins warm above recovery threshold
- **Manual Deadband** switch — forces heater and fans off for scheduled/manual override
- **Compressor protection** — the AC runs at least 2 minutes and rests at least 3 minutes between runs, including after a reboot or power cut
- **Outside-air fan hysteresis** — fans start when outside is 20 °F colder than the room and keep going while it stays 15 °F colder, so fans and AC don't keep swapping
- **Runtime-configurable** target temperature, hysteresis range, and freeze-recovery margin
- **Onboard NeoPixel LED** status: Solid Green (on), Solid Red (off), Blink Blue (fans running), etc.
- **Probe-fault fail-safe** — if the Room or Fins probe has no reading for 30 s, the heater and fans are held off, **Sensor Fault** turns on and Currently Running shows **Sensor Fault**. A single missed reading is ignored, and the DS18B20's 85 °C power-on glitch value is discarded.
- **Encrypted OTA updates** and a password-protected web UI

## Hardware

| Component | Details |
|---|---|
| Microcontroller | ESP32-C3-DevKitM-1 |
| Temperature Sensors | DS18B20 Dallas 1-Wire × 3 (Room, Fins, Outside) |
| Display | SSD1306 OLED 128×64 (I2C) |
| Relay Board | 2-Channel GPIO relay (Heater AC + External Fans) |
| Status LED | Onboard WS2811 NeoPixel (GPIO8) |
| AC Sensor Bias Resistors | 2× 10Ω 5W Axial Ceramic Cement resistors wired in parallel (5Ω / 5W combined), powered by 5V DC, switched by the Heater (AC) Relay |

## Wiring

| Signal | GPIO |
|---|---|
| Heater (AC) Relay | GPIO04 |
| External Fans Relay | GPIO05 |
| I2C SCL (OLED) | GPIO07 |
| I2C SDA (OLED) | GPIO09 |
| NeoPixel (Onboard LED) | GPIO08 |
| 1-Wire Bus (DS18B20) | GPIO10 |

## Getting Started

1. Copy `smart-cooler.yaml` into your ESPHome config folder (`/config/esphome/` on Home Assistant), and the shared files from [esphome-common](https://github.com/jcamm3/esphome-common) into its `common/` folder (once per Home Assistant). Fonts are downloaded from Google Fonts when it compiles.
2. Add the keys from [`secrets.example.yaml`](secrets.example.yaml) to that Home Assistant's `secrets.yaml`.
3. Install from the ESPHome dashboard (USB the first time, then over the air).
4. Open `http://<device-ip>` (digest login with `web_user` / `web_pass`) or adopt the device in Home Assistant. If Wi-Fi fails, the device starts a fallback hotspot named **Smart Cooler Fallback Hotspot**.
5. Update the DS18B20 addresses in `smart-cooler.yaml` to match your sensors (see **Sensor Addresses**).

## Control Logic

The main interval (5 s) runs a state machine. Higher items win:

1. **Power off** → heater and fans off; deadband and manual deadband cleared.
2. **Probe fault** (Room or Fins with no reading for 30 s) → heater and fans off until the probe reads again.
3. **Manual Deadband** → heater and fans off.
4. **Freeze Recovery** (fins ≤ 32 °F) → heater and fans off for at least 60 s, then until the fins read above `32 + margin`.
5. **Band control** around `target ± hysteresis`:
   - **Deadband:** idle until the room reaches the upper threshold.
   - **Room at or below the lower threshold:** stop cooling and enter deadband.
   - **Idle and room above target:** start the outside-air fans if outside ≤ room − 20 °F, otherwise the AC.
   - **Fans running:** keep running down to the lower threshold while outside ≤ room − 15 °F; otherwise switch to the AC.
   - **AC running:** hand over to the fans when the room is above the upper threshold and outside ≤ room − 20 °F.

The AC (bias-resistor relay) always gets its minimum run time (120 s) and rest time (180 s), except for safety stops (power off, probe fault, manual deadband, freeze recovery), which turn it off at once. The 180 s rest also applies after every boot. The tunables are in the `substitutions:` block at the top of `smart-cooler.yaml`.

## Test Mode

The **Test** card (from esphome-common's `test_mode.yaml`) is for bench tests. **Test Mode** has three settings:

| Setting | What happens |
|---|---|
| **Off** | Normal control. |
| **Manual Relays** | The control loop leaves Heater (AC) and External Fans alone, so you switch them by hand. |
| **Simulated Readings** | The control loop runs as normal, on **Simulated Room**, **Simulated Fins** and **Simulated Outside** instead of the probes. The OLED, Room Status and freeze recovery use the simulated values too. It works with the probes unplugged. |

- Every change of Test Mode, including back to Off, starts with both relays off and no deadband. Test Mode is **Off after every reboot** and turns itself **Off after 30 minutes**.
- While Test Mode is on, Currently Running starts with **Test:** and the OLED's second page shows **Test Mode** or **Simulated**. The LED blinks blue while Test Mode is on, then goes back to green (Power on) or red (Power off).
- Still active in Manual Relays: the interlock (the AC and fans are never on together), freeze protection (the AC turns off if the fins reach 32 °F) and the **AC rest guard**. Not active: probe faults, so you can test with probes unplugged.
- **AC rest guard (always on):** a Heater (AC) turn-on before the AC has rested 3 minutes is turned straight back off and logged, whoever asked for it. **AC Rest Remaining** on the Test card counts down the seconds until the AC may start (0 = it may start now). Entering or leaving Test Mode turns the AC off if it was running, which starts a new rest.

Test buttons:

- **Relay Click Test** (Manual Relays only) pulses the Heater (AC) relay, then the External Fans relay, 2 s each. Disconnect the AC and fans first. The 2 s AC pulse is let through the rest guard.
- **Show All LED Colours** shows each LED colour and blink for 2 s, then goes back to the normal LED.
- **Show All Display Pages** shows each OLED page for 2 s.

Example bench test in Simulated Readings: set Simulated Room to 40 and Simulated Outside to 70, and the AC starts (after its 3-minute rest); set Simulated Outside to 15, and the fans take over; set Simulated Fins to 30, and freeze recovery starts.

## Settings

| Parameter | Default | Range |
|---|---|---|
| Target Temperature | 34 °F | 34 – 121 °F |
| Hysteresis Range | 0.5 °F | 0 – 2 °F |
| Freeze Recovery Margin | 4 °F | 0 – 4 °F (added to 32 °F) |

## OLED Display Pages

The display cycles through 8 pages every 10 seconds:

| Page | Content |
|---|---|
| 1 | Clock + Room Temp + Target Temp |
| 2 | Currently Running (AC / FANS / DEADBAND / FREEZE / OFF / MANUAL DB) |
| 3 | Target Temperature |
| 4 | Room Temperature |
| 5 | Fins Temperature |
| 6 | Outside Temperature |
| 7 | Hysteresis Range |
| 8 | Freeze Recovery Margin |

## AC Sensor Bias Resistors

The two 10Ω 5W ceramic cement resistors are wired in parallel (5Ω combined) and powered from a 5V DC supply switched by the Heater (AC) Relay. They are wrapped around the AC unit's internal temperature sensor.

**Purpose:** When the heater (AC unit) is running, the resistors generate a small amount of heat (~5W) directly against the AC sensor. This prevents the AC unit's own sensor from reading the cold room air and triggering a false low-temperature shutdown or short-cycle, allowing the AC to run continuously under the ESPHome control logic.

**Electrical characteristics at 5V:**
- Each resistor: 10Ω, 0.5A, 2.5W
- Combined (parallel): 5Ω, 1A, 5W
- Both resistors operate well within their 5W rating

## Sensor Addresses (DS18B20)

Update these in `smart-cooler.yaml` to match your physical sensors:

| Sensor | 1-Wire Address |
|---|---|
| Room | `0x690417a1115aff28` |
| Fins | `0x990417a10ca3ff28` |
| Outside | `0x0e0417a116ffff28` |

## Moving to another Home Assistant

The device keeps its own API key, so the move needs no re-keying:

1. Copy `smart-cooler.yaml` to the new Home Assistant's ESPHome folder, and copy the `smart_cooler__encryption_key` line from the old Home Assistant's `secrets.yaml` to the new Home Assistant's.
2. Install from the new Home Assistant's ESPHome dashboard and adopt the device in the new Home Assistant, using the same key.
3. Remove the device from the old Home Assistant and ESPHome dashboard.

## License

MIT — see [LICENSE](LICENSE). © 2025–2026 John Camm
