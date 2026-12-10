# Xiaozhi AI Companion Kit (XIAO ESP32-C6)

A DIY voice-AI companion kit based on Xiaozhi and the Seeed Studio XIAO ESP32-C6. It captures speech through a microphone, connects to a voice-AI service over Wi-Fi, and plays responses through a speaker. A 128×64 OLED displays the character.

This repository shares the XIAO ESP32-C6 hardware configuration, wiring, firmware, and flashing instructions.

> This is an unofficial personal project. It is not an official, certified, or affiliated product of Xiaozhi or Seeed Studio.

## About this project

This is a personal build shared openly. Feel free to explore it, use it as a reference, adapt it for your own setup, or build something new from it.

When reusing or redistributing materials, follow the repository LICENSE and the license and copyright notices included with individual components. Check the source when you need implementation details.

## Features

- Voice input through an I2S microphone and audio response through a speaker
- Connection to a voice-AI service over Wi-Fi
- Character display and animated eyes on a 128×64 OLED
- Japanese UI
- Dedicated board configuration for XIAO ESP32-C6
- Wake-word model: `wn9s_hilexin`

The startup hint is displayed in Japanese as “ハイ・レイシン”. This is display localization only; the recognition model is unchanged. Use the wake phrase specified by the model.

## Required parts

- Seeed Studio XIAO ESP32-C6
- MS3625 I2S MEMS microphone module
- MAX98357A I2S amplifier module
- Small passive speaker
- 128×64 SSD1306 I2C OLED display
- Mini breadboard
- Jumper wires
- USB data cable for programming and power

The USB cable and power supply should be provided separately. Module appearance and pin layouts may vary by vendor.

## Wiring

| XIAO pin | ESP32-C6 GPIO | Connection |
| --- | ---: | --- |
| D0 | GPIO0 | MS3625 BCLK, MAX98357A BCLK |
| D1 | GPIO1 | MS3625 WS, MAX98357A LRC |
| D2 | GPIO2 | MS3625 SD |
| D3 | GPIO21 | MAX98357A DIN |
| D4 | GPIO22 | OLED SDA |
| D5 | GPIO23 | OLED SCL |
| D7 | GPIO17 | Action button |

- The microphone and amplifier share BCLK and WS.
- I2S audio input/output is configured for 24 kHz.
- The OLED driver uses I2C address `0x3C`. Change the configuration if your module uses another address.
- Connect the speaker between the MAX98357A `SPK+` and `SPK-` outputs. Do not connect `SPK-` to GND.
- Check module power, ground, and signal wiring before applying power.

## Easy flashing (browser)

A browser-based installer is provided so you can flash the board without setting up a development environment.

**[Open the firmware installer](https://downtheline0141.github.io/xiaozhi-c6-companion/installer/)**

1. Open the page in desktop Chrome or Edge.
2. Connect the XIAO ESP32-C6 using a USB data cable.
3. Click Install and select the serial port.
4. Follow the prompts to flash the firmware.
5. After boot, follow the on-device instructions to configure Wi-Fi and the service.

The installer becomes available once a prebuilt firmware binary has been published. Use desktop Chrome or Edge; mobile browsers and iOS are not supported by Web Serial.

## Build from source

### Requirements

- ESP-IDF v6.0.1 or later
- Python version required by ESP-IDF
- Git
- XIAO ESP32-C6 with USB connectivity

This project uses ESP-IDF, not Arduino or PlatformIO. Dependencies are managed by the ESP-IDF Component Manager.

### Build

1. Install ESP-IDF v6.0.1 or later and activate its environment.
2. Clone the repository:

```sh
git clone --recurse-submodules https://github.com/downtheline0141/xiaozhi-c6-companion.git
cd xiaozhi-c6-companion
```

3. Build from the repository root:

```sh
python scripts/build.py seeed/xiao-esp32-c6 --name xiao-esp32-c6
```

Japanese (`ja-JP`) is the default firmware language. To build another language, pass `--language LOCALE`.

### Flash over USB

Connect the board to your PC and specify its serial port:

```sh
idf.py -p PORT flash monitor
```

Replace `PORT` with the actual port name (for example, `COM12` on Windows). Do not flash firmware built for a different board or partition layout.

The 4 MB partition layout does not include a second application slot for OTA updates. Firmware updates are performed over USB.

## Troubleshooting

- **Serial port not found:** Check that the USB cable supports data, and verify the driver, port number, and connection.
- **OLED remains blank:** Check VCC/GND, SDA (GPIO22), SCL (GPIO23), and I2C address `0x3C`.
- **No voice detection:** Check the MS3625 SD, BCLK, and WS connections and microphone power.
- **No audio output:** Check MAX98357A DIN, BCLK, LRC, power, and speaker wiring. The speaker must be connected across SPK+ and SPK-.
- **Cannot connect to Wi-Fi or the service:** Follow the first-boot prompts to configure Wi-Fi, then verify network connectivity and service-side settings.

## Links

- [Source code and development history](https://github.com/downtheline0141/xiaozhi-c6-companion)
- [Browser firmware installer](https://downtheline0141.github.io/xiaozhi-c6-companion/installer/)
- [Upstream project: 78/xiaozhi-esp32](https://github.com/78/xiaozhi-esp32)
- [Third-party notices](THIRD_PARTY_NOTICES.md)
- [日本語README](README.md)
