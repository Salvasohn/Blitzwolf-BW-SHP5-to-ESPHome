# BlitzWolf BW-SHP5 with ESPHome

<img src="hardware/photos/bw-shp5.png" alt="BlitzWolf BW-SHP5 plug with two USB ports" width="360">

ESPHome firmware for the **BlitzWolf BW-SHP5** Wi-Fi plug (EU 230 V socket, two USB ports, power metering). It can be installed over the air from Tasmota, without opening the plug. Independent community project, not affiliated with BlitzWolf.

> **Mains voltage.** Use at your own risk. Never connect a serial adapter while the plug is connected to mains, see [hardware](hardware/README.md#safety).

## Status

Installed over the air on one unit (ESP8285, 1 MB flash) that ran Tasmota 13.3.0.1. The pinout comes from the Tasmota template; the meter needed a voltage correction, see [calibration](#meter-calibration); its accuracy has not been compared with a reference meter.

## Features

| Feature | Behaviour |
| --- | --- |
| Socket, USB | two switches; the last state is restored after a power cut |
| Button | one press: socket; two presses: USB |
| Metering | voltage, current, power; energy today, yesterday and total |
| Offline | no reboot when Wi-Fi or Home Assistant is away; fallback access point `BW-SHP5 Setup` |
| Version | the sensor "ESPHome version" shows the version tag of this repository |

## Requirements

- A BW-SHP5 running Tasmota. Installation from the manufacturer firmware is not covered here.
- ESPHome 2026.12 or newer: the Home Assistant add-on or the command line.

## Configuration

The whole firmware is one file, [`esphome/bw_shp5.yaml`](esphome/bw_shp5.yaml). It needs these secrets, see [`secrets.example.yaml`](esphome/secrets.example.yaml):

| Secret | Meaning |
| --- | --- |
| `wifi_ssid`, `wifi_password` | your 2.4 GHz network |
| `api_encryption_key` | 32 random bytes in base64, for Home Assistant |
| `ota_password` | protects later updates |
| `fallback_ap_password` | password of the access point, at least 8 characters |

Do not use the example values on a real device. `name` and `friendly_name` can be changed at the top of the YAML.

## Installation from Tasmota

1. In the Tasmota console run `Backlog Status 2; Status 4; Template` and compare with [hardware](hardware/README.md). Note the energy total if you need it: ESPHome starts at zero.
2. Save the Tasmota configuration (Configuration → Backup Configuration). It contains your Wi-Fi password: keep it private.
3. Build the firmware. With the ESPHome add-on: create a device, replace its YAML with `bw_shp5.yaml`, add the secrets, then Install → Manual download → **OTA format**. With the command line, after copying the example to `esphome/secrets.yaml`:

```bash
esphome compile esphome/bw_shp5.yaml
```

   The file is then `esphome/.esphome/build/bw-shp5/.pioenvs/bw-shp5/firmware.ota.bin`.

4. Compress it with gzip (on Windows, for example with 7-Zip, archive format **gzip**). The result is about 320 KB and ends in `.bin.gz`.

```bash
gzip -9 -k firmware.ota.bin
```

5. Unplug all loads. In Tasmota choose Firmware Upgrade → file upload and select the `.bin.gz` file.

### "Not enough space"

Check that you selected the gzip file. If so, first upload [`tasmota-minimal.bin.gz`](http://ota.tasmota.com/tasmota/release/) of your Tasmota version the same way, wait for the restart, then upload the ESPHome file.

### No connection afterwards

The plug opens the access point `BW-SHP5 Setup`. Connect to it to correct the Wi-Fi data or to upload firmware. If that does not work, the unit has to be opened.

## Updates

In the ESPHome add-on use Install → Wirelessly, or on the command line:

```bash
esphome run esphome/bw_shp5.yaml
```

## Meter calibration

With the meter's own coefficients the owner's unit showed 117.9 V on a 230 V mains. The firmware therefore multiplies voltage, power and energy by the voltage factor (1.95 until changed). To calibrate your unit, compare with a multimeter or plug-in power meter and set in Home Assistant (device page, "Voltage factor" and "Current factor"):

- Voltage factor = old factor × real voltage / shown voltage
- Current factor = old factor × real current / shown current (measure with a resistive load)

The values are kept across restarts and updates. The `voltage_factor` and `current_factor` substitutions in the YAML only set the start values.

## Energy counters

The button "Reset energy" sets all three counters to zero.

"Energy Today", "Energy Yesterday" and "Energy Total" are counted on the plug. The day changes at local midnight, using the time from Home Assistant; without it, "today" keeps counting. To limit flash wear the counters are saved every 15 minutes and before a restart or update, so a power cut loses at most 15 minutes. For the Home Assistant energy dashboard use "Energy Total".

## Development

CI builds the configuration with placeholder secrets on every pull request. Versions are listed in the [CHANGELOG](CHANGELOG.md) and tagged in git. Repository rules, also for AI agents: [AGENTS.md](AGENTS.md).

## License

Code and documentation: [MIT](LICENSE). Third-party material: [NOTICE](NOTICE.md).
