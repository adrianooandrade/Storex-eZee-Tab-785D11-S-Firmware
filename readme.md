# Firmware Source

Device:
Storex eZee Tab 785D11-S

Firmware:
`785D11-S-A20_K790_K7901L1C_PG_1311059_20131115.rar`

## Provenance

This firmware was originally distributed by Storex as firmware
for the eZee Tab 785D11-S.

The original Storex download URL is preserved in the project
documentation where available.

## Redistribution

The firmware is preserved here for historical/device-recovery
purposes, unchanged from the official defunct source:
http://www.storex.eu/download/fw/785D11-S-A20_K790_K7901L1C_PG_1311059_20131115.rar

No claim is made that the firmware is open-source or that Storex
granted a third party redistribution license.



## Specifications

| Specification | Details |
|---|---|
| CPU | Allwinner A20, Dual-Core Cortex-A7 @ 1.2 GHz |
| GPU | Mali-400 MP2 |
| RAM | 1 GB DDR3 |
| Storage | 4 / 8 GB |
| Display | 7.85" TFT, 1024×768, 4:3 |
| Touch | Capacitive multitouch |
| OS | Android 4.2 Jelly Bean |
| Rear Camera | 2 MP |
| Front Camera | 1.3 MP |
| Wi-Fi | 802.11 b/g/n |
| USB | micro-USB 2.0 / OTG |
| microSD | Supported |
| Battery | 3.7 V, 3500 mAh |
| Charger | 5 V / 2 A |
| Dimensions | 200 × 135 × 8.2 mm |
| Weight | ~300 g |


## Flash via microSD

### Requirements

- Windows PC
- microSD card
- PhoenixCard
- Correct 785D11-S firmware
- SD card reader

### Steps

1. Extract the `.rar` and find the firmware `.img` file.
2. Insert the microSD card into the PC. Everything on the card will be erased.
3. Open PhoenixCard.
4. Select the firmware `.img` using **Img File**.
5. Select the correct microSD drive.
6. Set **Write Mode → Startup**.
7. Click **Burn** and wait until it finishes.
8. Safely eject the microSD card.
9. Turn the tablet off and insert the card.
10. Turn the tablet on and let the firmware flash.
11. Do not remove the SD card or interrupt power during flashing.
12. When finished, power off, remove the SD card, and boot normally.

## Important

- The firmware must be specifically for the 785D11-S.
- Do not rename random files to `.img`.
- Do not use another Storex model's firmware.
- If the `.rar` does not contain an `.img`, verify the firmware package before flashing.
