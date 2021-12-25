# Firmware compiled from source for Wemos D1 mini (ESP8266) board and ESP32 Wemos D1 board

- [Official firmware versions](https://github.com/srg74/WLED-wemos-shield/tree/master/resources/Firmware/WLED_wemos_shield)

- [@Blazoncek experimental firmware](https://github.com/srg74/WLED-wemos-shield/tree/master/resources/experimental)

You can always [copy](https://github.com/srg74/WLED/tree/WLED_wemos_shield) WLED_wemos_shield branch and build your own .bin file.

## _Please use VSCode + PlatformIO IDE instead of Arduino IDE_

## Flashing firmware to ESP32 boards using Esptool

- Download Espressif [ESPtool](https://github.com/espressif/esptool)
- Download [bootloader](https://github.com/espressif/arduino-esp32/tree/master/tools/sdk/esp32/bin), we using bootloader_dio_40m.bin
- Download [partitions file](https://github.com/srg74/WLED-wemos-shield/tree/master/resources/Firmware/Partitions) regarding your board
- First erase flash memory

```./esptool.py --port /dev/YOUR_SERAIL_PORT erase_flash```
