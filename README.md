# 🦈 Bruce: ESP32-S3 DIY Edition

A custom build of [Bruce firmware](https://github.com/BruceDevices/firmware) for a homemade ESP32-S3 device with a 2.4" screen and joystick control.

## 🧰 Hardware

- ESP32-S3 N16R8
- 2.4" ILI9341 display (240×320)
- CC1101 radio module
- NRF24 module
- KY-023 joystick
- microSD card
- IR receiver and transmitter
- 
## ✨ Features

- 📡 Sub-GHz radio (CC1101)
- 📶 2.4 GHz tools (NRF24)
- 🔴 IR receiver and transmitter
- 💾 microSD card support
- 🕹️ Joystick navigation

## 🔋 Power notes

- CC1101 and NRF24 run on **3.3 V only**. Do not connect them to 5 V.
- If NRF24 is unstable, add a 10–100 µF capacitor between VCC and GND.
## 🔌 Pinout

| Module | Pins |
|---|---|
| ILI9341 display | CS 10, DC 9, RST 8, MOSI 11, SCK 12, MISO 13 |
| microSD | SCK 12, MISO 13, MOSI 11, CS 14 |
| CC1101 | SCK 18, MISO 16, MOSI 17, CS 15, GDO0 7, GDO2 6 |
| NRF24 | SCK 18, MISO 16, MOSI 17, CSN 39, CE 38 |
| KY-023 joystick | VRX 4, VRY 5, SW 40 |
| IR | TX 2, RX 21 |

## ⚡ Flashing

```
git clone --recursive https://github.com/kompotikks/bruce-esp32s3-ili9341
cd bruce-esp32s3-ili9341
pio run -e esp32s3-custom -t upload
```

If `pio` doesn't work, try this command instead (Linux):

```
~/.platformio/penv/bin/pio run -e esp32s3-custom -t upload
```

## ⚠️ Disclaimer

Use only on your own devices or with the owner's permission.

## ❤️ Credits

Based on [Bruce](https://github.com/BruceDevices/firmware). All credit for the firmware goes to its authors. See [LICENSE](LICENSE).
