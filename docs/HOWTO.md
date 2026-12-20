# Smart Cooler: how to use it

Keeps a cold storage room at its target temperature with an AC unit and outside-air fans, using two temperature probes (Room, and Fins on the AC) and an SHT30 temperature and humidity probe in the outside air. It is the ESP32-C3 build of the Cooler Monitor and works the same way, without the buzzer, board button, spare relays and Test card.

This guide covers everyday use and fixing problems. For the parts list, wiring and first install, see the [README](../README.md).

![Web page (example readings)](web-ui.png)

## Open the web page

1. Find the device's address: in Home Assistant open the device's page (**Settings → Devices & services → ESPHome**) and look at **IP Address** under Diagnostics.
2. Open `http://<IP address>` in a browser on the same network.
3. Log in with the web user name and password (`web_user` / `web_pass` in Home Assistant's `secrets.yaml`).

The top card shows the device's main readings in large tiles with short live charts. Below it, one card per group (Measurements, Alerts, Controls, Settings, Device, Diagnostics and any of the device's own groups), then **Firmware update** and **Log**, which open when you click their titles.

- The dot next to the name in the header is **green** while the page is receiving live updates and **red** when the connection drops. It reconnects by itself; reload the page if it stays red.
- Everything on the page is also on the device's page in Home Assistant, with history, so you can use either.
- If the device can't join Wi-Fi it starts its own hotspot, **Smart Cooler Fallback Hotspot**. Connect to it with a phone, and a page opens (or browse to `http://192.168.4.1`) where you can pick the Wi-Fi network and enter its password.

## What's on the page

| Card | What it shows |
|---|---|
| Top card | **Room Status**, the Room, Fins and Outside temperatures and **Outside Humidity** |
| **Measurements** | **Currently Running** (AC, Fans, Deadband, Freeze Recovery, Sensor Fault, Off…), **Freeze Recovery**, **AC Discharge Temperature** and **AC Temperature Drop** |
| **Alerts** | Sensor Fault, Room Too Warm, Room Too Cold, AC Not Cooling |
| **Controls** | Power Switch, Heater (AC), External Fans, Manual Deadband and the Thermostat |
| **Settings** | Target Temperature, Hysteresis Range, Freeze Recovery Margin and the alert limits |
| **Device** | Onboard LED, OLED Display, Restart, Safe Mode, Relay Click Test, Show All Display Pages |
| **Diagnostics** | Status, Uptime, WiFi Signal, Internal Temperature, IP Address, Version, Reset Reason, AC Rest Remaining, Log Level |

## Everyday use

**Set the temperature.** Change **Target Temperature** in Settings, or the setpoint on the Thermostat card in Home Assistant. The device cools when the room rises above the target and stops when it falls below it, within **Hysteresis Range** either side.

**How it cools.** When outside air is at least 20 °F colder than the room it runs the **External Fans**; they keep running while outside stays at least 15 °F colder. Otherwise it runs the AC (**Heater (AC)** powers the bias resistors on the AC's own sensor). The control loop runs the AC at least 2 minutes and rests it at least 3 minutes, also after a restart.

**Hold everything off for a while.** Turn on **Manual Deadband**.

**Is the AC really cooling?** **AC Discharge Temperature** is the air coming out of the AC, and **AC Temperature Drop** is how much colder that air is than the room, shown only while the AC runs. Note the drop your AC gives when it's working well; if it shrinks over time, clean the filter and check for ice before it gets bad enough to trip AC Not Cooling.

**Thermostat in Home Assistant.** Cool turns the Power Switch on, Off turns it off; the setpoint is Target Temperature.

## Power Switch

The **Power Switch** is the first row of **Controls**. It pauses the device without unplugging it, and it remembers its setting through restarts and power cuts. Readings keep updating while it is off, so Home Assistant's history has no gaps.

With the Power Switch **off**, the device is in bench mode:

- The AC and fans turn off once, then all automatic control stops: no control loop, alerts or AC rest countdown.
- You can switch every relay by hand, and **Relay Click Test** runs.
- Only the interlock stays (the AC and fans are never on together). **Disconnect the AC before switching it by hand**: nothing stops it short-cycling.
- The OLED goes off and the LED shows red.

Turning it back **on** turns the AC and fans off and hands them back to the control loop, which waits out the AC's 3-minute rest from your last change. The LED shows green and the OLED comes back if it was on. Setting the Thermostat to Off also turns the Power Switch off.

## Alerts

| Alert | Turns on when | What to do |
|---|---|---|
| **Room Too Warm** | The room is above Target + **Too Warm Margin** (default 5 °F) for 30 minutes | Check the door and the AC. |
| **Room Too Cold** | The room is below **Too Cold Limit** (default 32 °F) for 10 minutes | Check the AC isn't stuck on and the setpoint. |
| **AC Not Cooling** | The AC has been on 15 minutes but the fins aren't at least 5 °F colder than the room | Check AC power, ice, and the bias resistors. |
| **Sensor Fault** | The Room or Fins probe has no reading for 30 s | See Troubleshooting. The AC and fans are held off meanwhile. |

The first three stay off while the Power Switch is off and during a Sensor Fault. This board has no buzzer, so alerts are for Home Assistant notifications.

## Settings

| Setting | Default | Range | Meaning |
|---|---|---|---|
| Target Temperature | 34 °F | 34–121 °F | Room temperature to hold |
| Hysteresis Range | 0.5 °F | 0–2 °F | How far above and below target before it starts or stops |
| Freeze Recovery Margin | 4 °F | 0–4 °F | After a freeze stop, the fins must warm to 32 °F + this |
| Too Warm Margin | 5 °F | 2–20 °F | Room Too Warm limit, above target |
| Too Cold Limit | 32 °F | 25–40 °F | Room Too Cold limit |

## Testing on the bench

Turn the **Power Switch** off first (see above), and disconnect the loads. Then, in **Device**: **Relay Click Test** clicks Heater (AC), then External Fans, 2 s each. **Show All Display Pages** steps through the OLED pages. **AC Rest Remaining** in Diagnostics counts down until the AC may start again.

## Device and Diagnostics

- **Restart** reboots the device. Settings are kept.
- **Safe Mode** reboots into a minimal mode that only keeps Wi-Fi and updates running. Use it when the device keeps restarting or is too busy to take an update, then install the firmware again from Home Assistant.
- **Onboard LED** and **OLED Display** turn the board's LED and screen on or off.
- **Diagnostics** shows **Status** (connected to Home Assistant), **Uptime** since the last restart, **WiFi Signal**, the board's **Internal Temperature**, **IP Address** and the firmware **Version**.
- **Log Level** in Diagnostics sets how much the **Log** card (and the ESPHome dashboard's Logs) shows: DEBUG for the first 5 minutes after every restart, so you can watch the probes and SHT30 start, then INFO. Raise it to DEBUG again while you chase a problem; if you change it during those first 5 minutes, it stays as you set it. It shows only the levels built into the firmware, so to see every sensor reading, that version needs logging set to VERBOSE in its YAML.

## Updating the firmware

Install new versions from the ESPHome dashboard in Home Assistant (**Install → Wirelessly**). The **Firmware update** card on the web page can also take a `.bin` file built for this device.

If a new version doesn't start properly, the board goes back to the version it was running before (rollback), and **Version** in Diagnostics still shows the old number. Check the Version after every install. After an install, **Reset Reason** in Diagnostics shows why the board last restarted: an update shows a reboot request from OTA, a power cut shows a power-on event.

## Troubleshooting

| Problem | What to do |
|---|---|
| Heater (AC) turns itself straight back off when you switch it on | The AC rest guard: the AC rested less than 3 minutes. The Log says how long it has rested. Wait, or turn the Power Switch off for bench work. |
| **Sensor Fault** is on, and Currently Running shows Sensor Fault | The Room or Fins probe has given no reading for 30 s. The AC and fans are held off until it reads again. Check the probe plugs and wiring. If the Log shows **1-wire bus is held low**, the data wire is shorted to ground, a probe is wired backwards (it feels warm; unplug it straight away) or the 4.7 kΩ resistor goes to GND instead of 3.3 V. Unplug the probes and add them back one at a time to find the bad one. |
| Room and Fins read exactly 32.0 °F and never move | Same cause as "held low": the bus is stuck and the reads come back as zero. Treat it as a wiring fault, as above. |
| **Outside Temperature** or **Outside Humidity** shows a dash | The SHT30 isn't answering on I2C. Check its four wires, that VCC is on 3.3 V, and that the cable hasn't been extended. The fans won't start without an Outside reading; the AC still runs. |
| A temperature shows a dash but the others are fine | That probe's address in the YAML doesn't match the probe. The Log lists every probe found on the bus at start-up; put the right address in the YAML and install again. |
| **Freeze Recovery** is on and nothing runs | The fins reached 32 °F, so cooling stops for at least a minute and until the fins warm to 32 °F + **Freeze Recovery Margin**. This is normal after long AC runs; if it happens often, check the AC unit and the airflow over the fins. |
| **AC Temperature Drop** is small or near 0 while the AC runs | The AC is moving air but not cooling it: dirty filter, ice on the coil, or a refrigerant problem. If the drop is fine but the room still warms, check the door and the AC's size for the room. |
| **AC Discharge Temperature** shows a dash | Check that probe's plug and wiring. It's monitoring only, so the cooler keeps running without it. |
| The room stays warm and **AC Not Cooling** is on | The AC has been on for 15 minutes and the fins are not at least 5 °F colder than the room. Check the AC has power, isn't iced over, and that the bias resistors are still against its sensor. |
| The AC won't start when you switch it on | The AC must rest 3 minutes between runs, including after a restart. Wait, or see the AC rest notes above. |
| Fans and AC never run together | That's by design: the two relays are interlocked. |
| Switching Heater (AC) on by hand starts the AC straight away | On this board only the control loop enforces the AC's 3-minute rest. Don't cycle the AC by hand. |
| The web page won't open | Check the device has power and that you're on the same network. In Home Assistant, **Status** off means it's offline. If it can't reach Wi-Fi it starts its fallback hotspot (see [Open the web page](#open-the-web-page)). |
| The page loads but values don't change, or the dot is red | The device takes only a few page connections at a time. Close other tabs showing it and reload. |
| **WiFi Signal** is below about −75 dBm, or the device drops off now and then | Move the device or its antenna, or bring the access point closer. |
| The device keeps restarting | Open the **Log** card (or **Logs** in the ESPHome dashboard) and look for the last lines before the restart. Press **Safe Mode**, then install the firmware again. |
| After an install, **Version** still shows the old number | The new firmware didn't start and the board rolled back. Look at the install log in the ESPHome dashboard, and tell whoever maintains the YAML. |
| A reading shows a dash (–) | The device has no value for it yet (just restarted, or the sensor isn't answering). Wait a minute; if it stays, see the sensor rows above. |
