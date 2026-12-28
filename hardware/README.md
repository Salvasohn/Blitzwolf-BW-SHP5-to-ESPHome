# BlitzWolf BW-SHP5 hardware

ESPHome was installed over the air on the owner's unit on 2026-12-28. Results of single functions are not recorded.

## Owner's unit

Reported by Tasmota 13.3.0.1 on 2026-12-27:

- Module ESP8285N08, 1 MB flash, flash mode DOUT.
- Program size 638 KiB, free 364 KiB.
- The configured template equals the BW-SHP5 entry of [Tasmota v9.5.0](https://github.com/arendst/Tasmota/blob/v9.5.0/TEMPLATES.md): `[321,3072,320,3104,0,225,0,0,0,0,224,0,32,0]`, the same assignment as below.

## Pinout

From the Tasmota template `{"NAME":"SHP5","GPIO":[57,145,56,146,0,22,0,0,0,0,21,0,17],"FLAG":0,"BASE":18}`
([Tasmota TEMPLATES.md, v8.5.1](https://github.com/arendst/Tasmota/blob/v8.5.1/TEMPLATES.md)):

| GPIO | Function |
| --- | --- |
| 0 | LED 2, inverted |
| 1 | power meter TX (unused here) |
| 2 | LED 1, inverted |
| 3 | power meter RX |
| 5 | relay 2 (USB) |
| 14 | relay 1 (socket) |
| 16 | button |

## Notes

From the [blakadder device notes](https://github.com/blakadder/templates/blob/master/_templates/blitzwolf_SHP5):

- The meter is an HLW8032, which Tasmota drives as CSE7766 (4800 baud, even parity).
- The meter reports invalid readings below 5 W.
- Serial logging conflicts with the meter and can cause a boot loop.

## Meter reading

With ESPHome and no correction the owner's unit showed 117.9 V on a 230 V mains (2026-12-28). Probably the board's voltage divider differs from the one the meter coefficients assume; this was not checked on the board. The YAML applies a factor of 1.95.

## Open

- LED colours.
- Meter accuracy, and whether current needs a correction.

## Safety

The plug carries 230 V, and the low-voltage side must be treated as live. Never connect a serial adapter while it is plugged in.
