(esphome)=

# ESPHome Firmware

Alongside the 2.2.3 Arduino firmware, this fork provides an [ESPHome] configuration for the same hardware: a Wemos D1 Mini on the Brew Bubbles shield. Home Assistant picks the boards up through its built-in ESPHome integration, so the separate Brew Bubbles custom integration is no longer needed for them.

The configuration lives in the [`esphome/`] directory:

| File                         | Purpose                                                    |
| ---------------------------- | ---------------------------------------------------------- |
| `common/brewbubbles.yaml`    | Shared package: pins, bubble counting, probes, entities    |
| `brewbubbles1.yaml` … `5`    | One file per board: hostname, display name and API key     |
| `secrets.example.yaml`       | Template for `secrets.yaml` (Wi-Fi, web login, API keys)   |
| `requirements.txt`           | The ESPHome version the configs are tested with            |

```{contents}
:depth: 2
```

## Hardware Mapping

| Shield part                        | D1 Mini pin | GPIO   | ESPHome component          |
| ---------------------------------- | ----------- | ------ | -------------------------- |
| GP1A57HR photointerrupter          | D1          | GPIO5  | `pulse_counter`, pull-up   |
| Ambient DS18B20 ("ROOM" header)    | D2          | GPIO4  | `one_wire` + `dallas_temp` |
| Vessel DS18B20 ("VESSEL" header)   | D3          | GPIO0  | `one_wire` + `dallas_temp` |
| Reset button (active low)          | D5          | GPIO14 | `binary_sensor`, pull-up   |
| On-board LED (active low)          | D4          | GPIO2  | `status_led` light         |

Each probe has its own one-wire bus, so no sensor addresses need to be configured.

## How Bubbles Are Counted

The logic follows the original firmware (`src/bubbles.cpp` in the 2.2.3 source, see {ref}`esphome-223-firmware`):

- Rising edges on D1 are counted over a 60 second loop and scaled to bubbles per minute using the time that actually passed.
- **Bubbles per Minute** is the sliding average of the last 15 one-minute readings, the value the original reported as `bpm`. Until 15 readings exist, it averages the readings so far.
- **Bubbles per Minute (last minute)** is the raw reading of the most recent loop.
- **Total Bubbles** counts every bubble since the last boot. It is a `total_increasing` sensor, so Home Assistant statistics carry on across reboots.

The temperatures are read once a minute at 12-bit resolution, corrected by the calibration offset and averaged over the last 5 readings, as before. When a probe stops answering, its sensor becomes unknown straight away instead of averaging old values.

The window sizes and intervals are substitutions at the top of `common/brewbubbles.yaml`.

## Entities

| Entity                            | Type                | Notes                                          |
| --------------------------------- | ------------------- | ---------------------------------------------- |
| Bubbles per Minute                | Sensor              | `bubbles/min`, 15-minute average               |
| Bubbles per Minute (last minute)  | Sensor              | `bubbles/min`, raw 60 s reading                |
| Total Bubbles                     | Sensor              | Since boot, `total_increasing`                 |
| Ambient Temperature               | Sensor              | °C, unknown when no probe is connected         |
| Vessel Temperature                | Sensor              | °C, unknown when no probe is connected         |
| Ambient / Vessel Temperature Offset | Number (config)   | Calibration in °C, kept across reboots         |
| Wi-Fi Signal, Uptime, IP Address, ESPHome Version | Diagnostics | |
| Restart, Safe Mode Boot, Factory Reset | Button         |                                                |

## Compared With the Original Firmware

| Original 2.2.3                                       | ESPHome                                                                                     |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `/bubble/` JSON: `bpm`, `temp`, `ambient`            | Bubbles per Minute, Vessel Temperature and Ambient Temperature entities                     |
| `name` ("Fermenter 1")                               | `friendly_name` in the board file; rename the device in Home Assistant if you like          |
| `temp_unit` and the °F / °C setting                  | The device reports °C; Home Assistant converts to your unit system or a per-entity unit     |
| `calibrate.room`, `calibrate.vessel`                 | Temperature Offset numbers (in °C)                                                          |
| `datetime` of the last reading                       | The entity's "last updated" time in Home Assistant                                          |
| Web page on port 80                                  | ESPHome web server on port 80, behind the login from `secrets.yaml`                         |
| Wi-Fi set up through the "brewbubbles" access point  | Wi-Fi from `secrets.yaml`; a fallback hotspot named after the board opens if it can't connect |
| Brewer's Friend, Brewfather, ThingSpeak, URL targets | Not in the firmware; send the data from Home Assistant (for example with a `rest_command`)  |
| Firmware update check in the custom integration      | ESPHome update entities, shown when the ESPHome Device Builder add-on manages the boards    |
| Last readings restored after a quick reboot          | Averages start again after a reboot                                                         |
| LED flashes on each bubble                           | LED flashes on each bubble; while there is a warning or error it blinks that pattern instead |

Two behaviours differ in ways you may notice:

- **Probes are found at boot.** A DS18B20 plugged in while the board is running is not picked up until the next restart. Use the Restart button after connecting one.
- **The reset button factory-resets the board.** Hold it for 5 seconds. This clears Wi-Fi details entered through the captive portal and the calibration offsets. Wi-Fi details compiled in from `secrets.yaml` stay, so the board reconnects to that network afterwards.

## Building and Flashing

1. Install ESPHome in a virtual environment, or use the ESPHome Device Builder add-on in Home Assistant:

   ```bash
   python -m venv .venv
   .venv/bin/pip install -r esphome/requirements.txt
   ```

2. Copy `esphome/secrets.example.yaml` to `esphome/secrets.yaml` and fill it in. Give each board its own API key (`openssl rand -base64 32`). `secrets.yaml` is git-ignored.

3. Change `friendly_name` in the board files if your fermenters have other names.

4. Flash each board once over USB, since the 2.2.3 firmware has no compatible update path:

   ```bash
   cd esphome
   esphome run brewbubbles1.yaml --device COM3
   ```

   Use the D1 Mini's serial port (`/dev/ttyUSB0` on Linux). Later updates go over the network: `esphome run brewbubbles1.yaml`.

5. Home Assistant discovers the board. Accept it under **Settings → Devices & services** and enter the board's API key.

## Moving From the Custom Integration

For a board that was set up through the Brew Bubbles custom integration:

1. Note the entity IDs that automations, scripts, templates and dashboards use, such as `sensor.brew_bubbles_brewbubbles4_bubbles_per_minute`. Check `rest_command` and template definitions in `configuration.yaml` too, since Home Assistant's "Related" view does not list them.
2. Flash the board with ESPHome and add it through the ESPHome integration.
3. Delete the old Brew Bubbles integration entry for that board.
4. Rename the new ESPHome entities to the old entity IDs. Their units match the old ones (`bubbles/min` and °C), so the recorded history continues.

(esphome-223-firmware)=

## The 2.2.3 Firmware

ESPHome is the only firmware built from this repository. The PlatformIO source of the 2.2.3 firmware is no longer in the working tree. It is kept in three places:

- [`preserved/2.2.3/`] holds the released `firmware.bin` and `littlefs.bin`, the source archive `source-2.2.3.tar.gz` and the flash procedure. Use these to put a board back on 2.2.3.
- The git history up to the ESPHome conversion still contains the full `src/`, `data/` and `platformio.ini`.
- The [upstream repository] remains the reference for the original project.

[esphome]: https://esphome.io
[`esphome/`]: https://github.com/vanderMerkProjects/brew-bubbles-esphome-fork/tree/main/esphome
[`preserved/2.2.3/`]: https://github.com/vanderMerkProjects/brew-bubbles-esphome-fork/tree/main/preserved/2.2.3
[upstream repository]: https://github.com/lbussy/brew-bubbles
