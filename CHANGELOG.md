# Changelog

All notable changes to the Smart Cooler. The version matches `project: version` in the YAML.

## v1.21.0 — 2026-12-19

Brings the Smart Cooler in line with the Cooler Monitor so both coolers behave the same way.

### Changed
- **Power Switch off = bench mode** (as on the Cooler Monitor): the AC and fans turn off once, then all control stops, so each relay can be switched by hand. Before, the control loop forced them off every 5 s. Turning it back on turns both off and hands them back to the control loop.
- **Control loop** is now the Cooler Monitor's, line for line.
- The OLED, Room Status and freeze recovery use the readings the control loop last acted on.
- Currently Running and the OLED read the relays directly.
- Onboard LED keeps only its two used effects: Solid Green (running) and Solid Red (Power Switch off).

### Added
- **AC rest guard:** with the Power Switch on, turning Heater (AC) on by hand before the AC has rested 3 minutes is refused and logged.
- **AC Rest Remaining** in Diagnostics.
- **Relay Click Test** and **Show All Display Pages** buttons in Device.

### Removed
- Hidden leftovers nothing used: AC State, Fan State, Deadband State, Power State, Manual Deadband (hidden copy), Target Temp, Hysteresis and Freeze Recovery Temp, and the `ac_state`, `fan_state` and `power_state` globals.
- LED effects Solid Blue, Solid White, Blink Blue/Green/Red/White and Rainbow.

## v1.20.0 — 2026-12-19

### Added
- **AC Discharge Temperature:** a third DS18B20 (`0x520923b09941f428`) on the GPIO10 bus, in the air leaving the AC. Monitoring only: not used by the control loop and no Sensor Fault.
- **AC Temperature Drop:** Room minus AC Discharge while the AC runs (blank while it rests), to show whether the AC is really cooling.

## v1.18.2 — 2026-12-19

### Changed
- **Start-up logging:** the Log shows DEBUG for the first 5 minutes after boot, so the probes, SHT30 and relays can be checked as they start, then drops to INFO. If Log Level is changed by hand during those 5 minutes, it is left as set.

## v1.18.1 — 2026-12-19

### Changed
- New DS18B20 probes for Room and Fins, on the shared 1-Wire bus (GPIO10) by address: Room `0x790623b285d4d028`, Fins `0x470923b099a59a28`. (The one-probe-per-pin layout tried in v1.19.0 was reverted.)

## v1.18.0 — 2026-12-16

### Changed
- **Outside Temperature** now comes from an **SHT30** temperature and humidity probe on the I2C bus (0x44) instead of the third DS18B20. The entity keeps its name and ID, so Home Assistant history and the control loop carry on unchanged. A missed SHT30 reading for 15 s counts as no reading, as before.
- The I2C bus runs at 100 kHz (was 400 kHz) for the SHT30's cable.

### Added
- **Outside Humidity** in Measurements.

### Upgrading
- Wire the SHT30 to 3.3 V, GND, SDA and SCL (see the README). The Outside DS18B20 is no longer used; you can remove it from the 1-Wire bus.

## v1.17.4 — 2026-12-15

### Changed
- The SNTP clock comes from esphome-common v2.12.0 (`time.yaml`) instead of the device's own copy. Same servers, time zone and id (`sntp_time`), so nothing changes on the device.

## v1.17.3 — 2026-12-15

### Changed
- `wifi: reboot_timeout: 0s` now comes from esphome-common v2.11.0 (`system.yaml`); the device's own line is removed. No change in behaviour.
- Removed `show_test_card: false` from the display (it is the default).

## v1.17.2 — 2026-12-14

### Changed
- The DS18B20 1-Wire bus is back on **GPIO10**. GPIO10 was fine: the "1-wire bus is held low" fault came from the probes or their wiring, and the original probes read correctly on GPIO10. Move the data wire back if it is on GPIO6.

## v1.17.1 — 2026-12-14

### Changed
- Logging comes from esphome-common v2.9.0: compiled at DEBUG and changeable while the device runs with the new **Log Level** select in Diagnostics (back to the start level at every restart). This device starts at INFO, as before, and can be raised to DEBUG.

## v1.17.0 — 2026-12-14

### Changed
- The DS18B20 1-Wire bus moved from **GPIO10** to **GPIO6**, to rule out the pin while tracking down "1-wire bus is held low". Move the data wire (and the 4.7 kΩ pull-up's data end) to GPIO6.

## v1.16.0 — 2026-12-13

### Changed
- Web page groups now match cooler-monitor. These duplicate entities are hidden (`internal: true`) from the web page and Home Assistant, but still drive the OLED and control loop:
  - Measurements: **AC State**, **Fan State**, **Deadband State** (shown by Currently Running), **Manual Deadband** read-only copy (the switch is in Controls) and **Power State** (shown by the Power Switch).
  - Diagnostics: **Target Temp**, **Hysteresis** and **Freeze Recovery Temp** (the Settings numbers show these).

### Upgrading
- Home Assistant lists the eight hidden entities as no longer provided. Delete them under Settings > Entities.

## v1.15.0 — 2026-12-13

### Changed
- Shorter, tidier entity names (as cooler-monitor v2.7.0): Enable Deadband (Manual) → **Manual Deadband**; FAN State → **Fan State**; DEADBAND State → **Deadband State**; and no leading space on **Room Temperature**, **Currently Running** and **Room Status**.

### Upgrading
- If Home Assistant shows a renamed entity as a new one, give it the old entity's ID (delete the old one first) to keep its history and every automation and dashboard that uses it.

## v1.14.0 — 2026-12-13

### Added
- **Alerts** card on the web page (from cooler-monitor v2.6.0, without the buzzer, which this board doesn't have), with Sensor Fault (moved from Measurements) and three new alerts for Home Assistant notifications:
  - **Room Too Warm**: above Target Temperature + **Too Warm Margin** (default 5 °F) for 30 minutes (door left open, or the AC cannot keep up). Clears 1 °F below that line.
  - **Room Too Cold**: below **Too Cold Limit** (default 32 °F) for 10 minutes (produce can freeze; the AC or bias heater may be stuck on). Clears 1 °F above it.
  - **AC Not Cooling**: the AC has been on for 15 minutes but the fins are not at least 5 °F colder than the room (failed, iced over, or no power).
- All three stay clear during a Sensor Fault and while the Power Switch is off. **Too Warm Margin** and **Too Cold Limit** are in Settings.

## v1.13.0 — 2026-12-13

### Changed
- **Power Switch** comes from esphome-common (`power.yaml`), as on cooler-monitor v2.5.0. It is the first row of Controls (it was in Device). Off: the AC and fans stay off, the OLED goes off and the LED shows red. On: the LED shows green and the OLED comes back if it was on before. It now starts **on** for a new or wiped board (it used to start off) and remembers its setting across reboots and power cuts.

### Upgrading
- The Power Switch is a new entity in Home Assistant (the old name started with a space). Delete the old one, and point any automation that used it at the new Power Switch. The Thermostat follows the new one by itself.

## v1.12.0 — 2026-12-13

### Added
- **Thermostat** climate entity (from cooler-monitor v2.3.0), in °F, for Home Assistant's thermostat card. It is a front end only:
  - Mode **Cool** / **Off** turns the Power Switch on and off.
  - The setpoint is Target Temperature, in whole °F from 34 to 121.
  - The action shows **Cooling** while the AC runs, **Fan** while the outside-air fans run, **Idle** otherwise, and **Off** when the Power Switch is off.
  - Changes made from the web page or the existing entities show up on the thermostat within 5 s.

## v1.11.0 — 2026-12-13

### Changed
- Wi-Fi `reboot_timeout: 0s` (from cooler-monitor v2.4.0): Smart Cooler no longer reboots, and resets its relays, after 15 minutes without Wi-Fi. The control loop runs on its own without the network. The shared `system.yaml` already does the same for Home Assistant.

## v1.10.0 — 2026-12-13

First step in bringing Smart Cooler forward one change at a time, after v1.7.0 and v1.8.0 wouldn't run on the ESP32-C3. Each step is installed over the air, so a build that resets rolls back by itself.

### Added
- **Reset Reason** (Diagnostics), from ESPHome's debug component: why the board last restarted. After an install rolls back, it shows why the new build reset.

## v1.9.0 — 2026-12-13

### Removed
- **Test Mode, the AC rest guard and AC Rest Remaining** (v1.7.0 and v1.8.0). Those builds reset within a minute of starting on the ESP32-C3-DevKitM-1, so each over-the-air install rolled back, and a USB install left the board unable to boot. The cause wasn't found. The firmware is back to v1.6.0's code: the control fixes from cooler-monitor v2.2.0 stay. cooler-monitor keeps Test Mode.

### Upgrading
- If the board is stuck restarting, install over USB (ESPHome: Install, Manual download, Factory format, then web.esphome.io).

## v1.8.0 — 2026-12-13

### Added
- **AC Rest Remaining** (Test card, under Test Mode): seconds until the AC may start again after its 3-minute rest, updated every 2 s; 0 when it may start now or is running. A Heater (AC) turn-on before it reaches 0 is refused by the AC rest guard.

### Fixed
- README: changing Test Mode only restarts the AC's rest when the AC was running.

## v1.7.0 — 2026-12-13

### Added
- **Test Mode** (esphome-common v2.7.0 `test_mode.yaml`) and a **Test** card:
  - **Manual Relays:** the control loop lets go of Heater (AC) and External Fans so you can switch them by hand. The interlock, freeze protection (AC off at fins ≤ 32 °F) and the AC rest guard stay on; probe faults don't stop a test.
  - **Simulated Readings:** the control loop runs on new **Simulated Room**, **Simulated Fins** and **Simulated Outside** numbers instead of the probes. The OLED, Room Status and freeze recovery follow the simulated values, and it works with the probes unplugged.
  - Off at every boot and after 30 minutes. Each change starts from both relays off and no deadband. The LED blinks blue while Test Mode is on. **Test Mode On** is with the Measurements.
  - Currently Running starts with **Test:**, and the OLED's second page shows **Test Mode** or **Simulated**.
- Test buttons: **Relay Click Test** (Manual Relays only: each relay for 2 s), **Show All LED Colours** and **Show All Display Pages**. The display stops rotating while it steps through the pages.
- **AC rest guard:** a Heater (AC) turn-on before the AC has rested `min_ac_off_s` (3 min) is turned straight back off and logged, from any source. A refused try doesn't restart the rest time. The control loop already waited, so this only catches manual switching.

### Upgrading
- Copy esphome-common v2.7.0's `test_mode.yaml` into each Home Assistant's `common/` folder first. The deploy script now includes it.

## v1.6.0 — 2026-12-13

Brings over the control fixes from cooler-monitor v2.2.0. The ESP32-C3 pins, OLED and LED are unchanged.

### Fixed
- **Fan/AC relay glitch:** the control loop read the fan relay once at the start of each 5 s check. On the check where the fans started, the AC was turned on in the same pass and the interlock shut the fans straight off. The loop now reads the relays live and decides one mode per check.
- **Dead probes went unnoticed:** `filter_out: nan` kept a failed probe's last good value, so control ran on a stale reading. Failed reads now pass through. After 30 s with no Room or Fins reading, the heater and fans are held off, the new **Sensor Fault** entity turns on, and Currently Running, Room Status and the OLED show the fault. A single missed reading holds the current state. An Outside probe with no reading turns Sensor Fault on but doesn't stop control; the fans just won't start.
- The DS18B20 85 °C power-on-reset value is discarded instead of being used.
- Freeze recovery no longer ends early when the fins probe has no reading.
- Currently Running and the OLED show Freeze Recovery ahead of AC, Fans and Deadband (it was hidden behind Deadband).
- The AC State, FAN State and Power State entities always match the real relays.

### Added
- **Compressor protection:** the AC runs at least 120 s before a normal stop and rests at least 180 s before restarting, including after every boot. Safety stops are immediate.
- **Outside-air fan hysteresis:** fans start at outside ≤ room − 20 °F and keep running while outside ≤ room − 15 °F. Fans now cool down to the lower threshold (into deadband) instead of stopping at the upper threshold and handing over to the AC.
- **Sensor Fault** binary sensor (device class problem), for Home Assistant alerts.
- `substitutions:` block with the control tunables (freeze temperature, AC minimum run and rest times, fan deltas, probe-fault delay).

### Removed
- The boot check for a missing room reading (it ran before the first reading, and the relays already start off) and the "reading above 125 °F" handlers (they only logged).
- The `target`, `hysteresis` and `margin` globals; the loop reads the settings directly.

### Changed
- Room Status is now Above Target / Ok / Below Target against the `target ± hysteresis` band, plus Sensor Fault and Unknown. Its id changed from `pressure_status` to `room_status`; the entity name is unchanged.
- The control loop logs only when something changes.

### Upgrading
- Flash over the air. Expect the AC to wait 3 minutes after the restart before it starts.

## v1.5.0 — 2026-12-13

### Changed
- **New project: Smart Cooler.** This repo started as a copy of [cooler-monitor](https://github.com/jcamm3/cooler-monitor), with its history, and was reverted to cooler-monitor v1.4.0, the last ESP32-C3-DevKitM-1 build. The control logic, hardware and pins are unchanged from v1.4.0. Entries below this one are cooler-monitor's history.
- Renamed so it can run beside cooler-monitor on the same Home Assistant: the device name is `smart-cooler` ("Smart Cooler"), the config file is `smart-cooler.yaml`, the API key secret is `smart_cooler__encryption_key`, and the fallback hotspot is **Smart Cooler Fallback Hotspot**.

### Upgrading
- Add `smart_cooler__encryption_key` (a new key, not cooler-monitor's) to the Home Assistant's `secrets.yaml`; the other secrets are shared.
- Flash over USB the first time. Firmware from before v1.3 used a different OTA password, so an over-the-air update won't be accepted.
- Adopt it in Home Assistant as a new device, **Smart Cooler**.

## v1.4.0 — 2026-12-11

### Changed
- Web page uses the esphome-common v2.0.0 core groups: Measurements, Controls, Settings, Device, Board I/O, Diagnostics (empty ones are not shown). No device groups. The old device-specific groups and the System group are gone; Restart and Safe Mode are under Device.
- The top card shows the main readings first.
- Requires esphome-common v2.0.0: copy its `system.yaml` into `common/` together with this file.

## v1.3.8 — 2026-12-11

### Changed
- Web page groups follow the esphome-common layout (v1.5.0): device groups, then Settings, Device, System. Power Switch, OLED Display and Onboard LED are in the shared **Device** group (OLED Display and Onboard LED had no group, so they showed in a second Settings card).

## v1.3.7 — 2026-12-11

### Changed
- Shorter device comment (the web page subtitle): `Cooler controller`.

## v1.3.6 — 2026-12-11

### Changed
- Web page section headers have no emoji icons (for example `Settings` instead of `⚙️ Settings`), matching every jcamm3 ESPHome device.

## v1.3.5 — 2026-12-11

### Changed
- Web page: uses the shared esphome-common page (`ui/`, esphome-common v1.3.0). `esphome: comment:` starts with `ui:cold`, which picks the device drawing.

## v1.3.4 — 2026-12-08

### Changed
- OTA migration finished: updates are encrypted with the device's API key; the temporary `password` / `allow_plaintext_upload` lines and their secret are removed.
- Browser upload enabled (`ota: platform: web_server`), protected by the web login.

## v1.3.3 — 2026-12-08

### Changed
- Secrets use the names the ESPHome dashboard writes: `cooler_monitor__encryption_key` and `cooler_monitor__ota_password`.

## v1.3.2 — 2026-12-08

### Changed
- The API key comes from this device's own secret, `cooler_monitor_api_key`, instead of the shared `api_encryption_key`. OTA updates are encrypted with the same key.
- The OTA password secret is renamed `cooler_monitor_ota_password` (was `cooler_ota_password`), so every secret starts with the device name.

## v1.3.1 — 2026-12-08

### Changed
- File renamed to `cooler-monitor.yaml`, and the device name set to `cooler-monitor` / "Cooler Monitor", to match Home Assistant. The repo, the device and the file now share one name.
- Web UI settings come from `common/web_ui.yaml` and the diagnostics from `common/system.yaml` ([esphome-common](https://github.com/jcamm3/esphome-common)) instead of a copy inside this file. Same entities as before, plus a **Safe Mode** button.

## v1.3.0 — 2026-12-06

### Security
- API key, fallback-AP password and web UI login come from `secrets.yaml`; the web UI uses digest authentication.
- OTA uses encryption with the API key (ESPHome 2026.9+). See README for the two-step migration.

### Changed (shared layout for all jcamm3 ESPHome projects)
- `cooler.yaml` moved from `.esphome/` to the repository root.
- Fonts come from Google Fonts at compile time (Arimo replaces Arial), so no font files are needed.
- Diagnostics are one identical **📊 System** block: Status, Restart, Uptime, Uptime (formatted), WiFi Signal, Internal Temperature, IP Address, Connected SSID, ESPHome Version.
- File header, section names and web UI groups follow the shared layout; `secrets.example.yaml` lists the secrets.

### Home Assistant entity changes
- **Restart** is now a button. The old restart switch shows as unavailable and can be deleted.
- **WiFi Signal** is new.

### Removed
- Unused fonts (Open Sans, Silkscreen, extra Roboto/Arial sizes).

## v1.2.1 — 2025-06-28

### Fixed
- Freeze Recovery script was never triggered — added `freeze_recovery_script.execute()` call to the main 5s control loop when fins ≤ 32 °F and recovery is not already active.
- Heater activation conditions now check `fan_state` to prevent `ac_state` and `fan_state` flags both being set to true in the same evaluation tick (relay interlock prevented physical conflict, but state flags were inconsistent).
- `Currently Running` text sensor now correctly surfaces `Manual Deadband` as the highest-priority status, matching OLED page 2 behavior.
- `show_test_card` set to `false` — removes the test pattern flash on every reboot.
- Corrected stale log message from `"15s interval logic executed"` to `"5s interval logic executed"`.

### Documentation
- Added AC Sensor Bias Resistors to hardware table and dedicated notes section: 2× 10Ω 5W ceramic cement resistors wired in parallel (5Ω / 5W combined), powered by 5V DC, switched by the Heater (AC) Relay, wrapped around the AC unit's internal temperature sensor to prevent false low-temperature shutdowns.

## v1.2.0 — 2025-06-18

### Changed
- Bumped version to 1.2.0 in file header.

## v1.1.2 — 2025-06-27

### Fixed
- Manual Deadband now forcibly disables heater and fans when active, regardless of temperature logic state.

## v1.1.1 — 2025-06-22

### Added
- `manual_deadband_state` global variable and `Enable Deadband (Manual)` template switch.
- Manual Deadband binary sensor and OLED page 2 status label ("MANUAL DB").
- Manual deadband override block in main 5 s control loop.

### Changed
- OLED page 2 "Currently Running" now surfaces MANUAL DB as the highest-priority status.

## v1.1.0 — 2025-06-18

### Added
- Freeze Recovery script: pauses cooling when fins ≤ 32 °F, waits until fins warm above `32 + safety_margin` before resuming.
- `freeze_recovery` global and `Freeze Recovery` binary sensor.
- `Freeze Recovery Margin` number control (runtime-settable, 0–4 °F added to 32 °F floor).
- `Freeze Recovery Temp` template sensor reflecting current recovery threshold.
- OLED pages 7 (Hysteresis) and 8 (Recovery Margin).
- Web server v3 with sorting groups: Relays, Environment, Config, Status.
- Manual `OLED Display` template switch.
- ` Power Switch` template switch with LED feedback (green on / red off).
- Sensor error handler: readings above 125 °F log an error and retry after 30 s.
- Safe boot: relays disabled if room sensor is NaN at startup.

### Changed
- Board updated from Seeed XIAO ESP32-C3 to **ESP32-C3-DevKitM-1**.
- Temperature sensors changed from SHT30 (I2C temp/humidity) to **3× DS18B20** (1-Wire: Room, Fins, Outside).
- GPIO assignments revised to match DevKitM-1 layout (see README).
- LED driver changed from `neopixelbus` to `esp32_rmt_led_strip` (WS2811 GRB).
- I2C SDA/SCL updated to GPIO9/GPIO7.
- NTP timezone set to `America/New_York`.
- Heater and fan relays configured with `interlock` to prevent simultaneous activation.

## v1.0.0 — 2025-06-09

### Added
- Initial release for Smart Cooler.
- Core logic for relay / temperature / fan control.
- OLED status display with multi-page info.
- Web server & Home Assistant integration.
- Runtime configuration for setpoint, hysteresis, and margin.
- Secure OTA and API integration.
