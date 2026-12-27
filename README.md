# BlitzWolf BW-SHP5 with ESPHome

ESPHome firmware for the **BlitzWolf BW-SHP5** Wi-Fi plug (230 V socket, two USB ports, power metering). Independent project, not affiliated with BlitzWolf.

**State: builds, not yet installed on hardware.** Pinout and sources: [hardware](hardware/README.md).

## Features

| Feature | Behaviour |
| --- | --- |
| Socket, USB | two switches; last state restored after a power cut |
| Button | one press: socket; two presses: USB |
| Metering | voltage, current, power, energy |
| Offline | no reboot when Wi-Fi or Home Assistant is away; fallback access point `BW-SHP5 Setup` |

## Installation from Tasmota (over the air)

The plug stays closed. If the new firmware cannot be reached, the fallback access point is the way back; otherwise the unit has to be opened.

1. In the Tasmota console run `Backlog Status 2; Status 4; Template` and check the values against [hardware](hardware/README.md).
2. Save the Tasmota configuration (Configuration → Backup Configuration). It contains your Wi-Fi password: keep it private.
3. Copy [`secrets.example.yaml`](esphome/secrets.example.yaml) to `esphome/secrets.yaml` and fill in real values. Check the Wi-Fi name and password twice.
4. Build:

```bash
esphome compile esphome/bw_shp5.yaml
```

5. In Tasmota, choose Firmware Upgrade → file upload and select `firmware.ota.bin` from `esphome/.esphome/build/bw-shp5/.pioenvs/bw-shp5/`. With the ESPHome dashboard, use the "OTA format" download instead.
6. If Tasmota reports too little space, install `tasmota-minimal.bin` first, or upload the gzipped `firmware.ota.bin.gz`.

Later updates:

```bash
esphome run esphome/bw_shp5.yaml
```

## Rules

[AGENTS.md](AGENTS.md). Changes: [CHANGELOG](CHANGELOG.md). Third-party material: [NOTICE](NOTICE.md). License: [MIT](LICENSE).
