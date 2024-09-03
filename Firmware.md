# Firmware compiled from source for Wemos D1 mini (ESP8266) board and ESP32 Wemos D1 board

- [Official firmware versions](https://github.com/srg74/WLED-wemos-shield/tree/master/resources/Firmware/WLED_wemos_shield)

- [@Blazoncek experimental firmware](https://github.com/srg74/WLED-wemos-shield/tree/master/resources/experimental)

You can always [copy](https://github.com/srg74/WLED/tree/WLED_wemos_shield) WLED_wemos_shield branch and build your own .bin file.

## _Please use VSCode + PlatformIO IDE instead of Arduino IDE_

## Flashing firmware to ESP32 boards using Esptool

- Download Espressif [ESPtool](https://github.com/espressif/esptool) and install it
- Download [bootloader](https://github.com/espressif/arduino-esp32/tree/2.0.5/tools/sdk/esp32/bin), we using _bootloader_dio_40m.bin_
- Download [partitions file](https://github.com/srg74/WLED-wemos-shield/tree/master/resources/Firmware/Partitions) regarding your board
- Download [firmware file](https://github.com/srg74/WLED-wemos-shield/tree/master/resources/Firmware/%40Aircoookie/Latest) regarding your project
- Create folder _Flash_ and copy all files downloaded to folder
- First erase flash memory

```./esptool.py --port /dev/YOUR_SERIAL_PORT erase_flash```

- Now you can flash all files to flash memory. Example given is for 4mb partition. For different memory size use different partition_YOUR-MEMORY-SIZE.bin file

Unix command:

```./esptool.py --port /dev/YOUR_SERIAL_PORT  -b 460800 --before default_reset --after hard_reset --chip esp32 write_flash --flash_mode dio --flash_size detect 0x00001000 bootloader_dio_40m.bin 0x00008000 partition_4mb.bin 0x00010000 esp32_no_mods.bin```

Windows command:

```esptool.exe --port YOUR_SERIAL_PORT -b 460800 --before default_reset --after hard_reset --chip esp32 write_flash --flash_mode dio --flash_size detect 0x00001000 bootloader_dio_40m.bin 0x00008000 partition_4mb.bin 0x00010000 esp32_no_mods.bin```

- Wait few moments and done!
