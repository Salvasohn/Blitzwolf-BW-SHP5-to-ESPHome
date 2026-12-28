# Changelog

## 00.00.07 — 2026-12-28

- "Voltage factor" and "Current factor" are adjustable in Home Assistant.
- Button "Reset energy" clears today, yesterday and total.
- Not yet verified on hardware.

## 00.00.06 — 2026-12-28

- Correct voltage, power and energy by a factor of 1.95 (117.9 V shown on 230 V mains). Not yet verified on hardware.
- Add the product picture and the sponsor button.

## 00.00.05 — 2026-12-28

- Replace "Energy" with "Energy Today", "Energy Yesterday" and "Energy Total" (kWh), kept across reboots. Not yet verified on hardware.

## 00.00.04 — 2026-12-28

- "ESPHome version" shows the version tag of this repository.
- Documentation for public use; owner reports a successful installation.
- Workflows follow the default branch `master`.
- Commits 00.00.01 to 00.00.03 were re-created once with the owner as author, at the owner's request.

## 00.00.03 — 2026-12-27

- Record the owner's unit: ESP8285, 1 MB flash, template as expected.
- Installation: the firmware has to be uploaded gzipped. Not yet tried.

## 00.00.02 — 2026-12-27

- Fix the invalid CI workflow file.

## 00.00.01 — 2026-12-27

- Initial setup: repository rules and agent roles from ShellyButton1-Dev, CI, version tagging.
- First ESPHome configuration from the Tasmota template: socket and USB relays, button, LEDs, power metering. Not yet verified on hardware.
