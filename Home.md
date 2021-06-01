# 👋 Welcome to the WLED Wemos shield wiki!
[![](https://img.shields.io/github/v/release/srg74/WLED-wemos-shield)](https://img.shields.io/github/v/release/srg74/WLED-wemos-shield)
## ➡️ How to start?

1. Before you start ordering parts and shield PCBs, choose your [build configuration](https://github.com/srg74/WLED-wemos-shield/wiki/Options) that are suitable for your project<br>
_You can also build a shield with [bare minimum](https://github.com/srg74/WLED-wemos-shield/wiki/Bare-minimum) functionality_

2. [Order PCB](https://github.com/srg74/WLED-wemos-shield/wiki/PCB-orders)

3. Order all [parts](https://github.com/srg74/WLED-wemos-shield/wiki/Order-components) you will need for your project

3. [Assemble](https://github.com/srg74/WLED-wemos-shield/wiki/Assembly) your shield with chosen components

4. [Pretest](https://github.com/srg74/WLED-wemos-shield/wiki/Check) your shield to assure everything is assembled correctly

6. Flash [Firmware](https://github.com/srg74/WLED-wemos-shield/wiki/Firmware) for ESP8266 or ESP32 boards. Or build your own from <a href=https://github.com/Aircoookie/WLED>source</a> in VSCode with PlatformIO

6. _Optionally:_ Print [enclosure](https://github.com/srg74/WLED-wemos-shield/wiki/Enclosures).

If you need help with something or have questions feel free to [ask](https://github.com/srg74/WLED-wemos-shield/issues) or [visit WLED Discord](https://discord.gg/KuqP7NE).

ℹ️ This guide was made for WLED wemos shield **v2.0** / **v2.1**. If you use another version please use Github [history feature](https://github.com/srg74/WLED-wemos-shield/wiki/Check/_history).

## 🚀 Overview

![Wemos shield set](https://github.com/srg74/WLED-wemos-shield/blob/master/resources/Images/wiki/board-powered.jpg)

![Wemos shield set](https://github.com/srg74/WLED-wemos-shield/blob/master/resources/Images/wiki/set-full.jpg)

0. [If somebody lost a trace](https://github.com/srg74/WLED-wemos-shield/blob/master/resources/BOM.pdf) - Bill of materials.
1. Very easy to assemble due to use of thru hole parts. No need to deal with SMD parts.
2. Relay is used to reduce energy consumption.
3. Fused LED power output and Development board power input.
4. Can be used with 2 types of development boards Wemos D1 mini and ESP32 D1.
5. Various configurations to use for different purposes and different types of LED strip.
6. User can choose between precompiled binary and compile his own.

***

![Wemos D1 mini original](https://github.com/srg74/WLED-wemos-shield/blob/master/resources/Images/Wemos_orig.jpg)
![Wemos D1 mini clone](https://github.com/srg74/WLED-wemos-shield/blob/master/resources/Images/Wemos_clone.jpg)

Shield pinout:
For ESP8266 based boards:
* GPIO0 - D3 - Default button (or CLK for APA102)
* GPIO2 - D4 - Default LED out (DI for APA102 strip)
* GPIO14 - D5 - IR receiver or optional button
* GPIO12 - D6 - Relay
* GPIO13 - D7 - Dallas temperature sensor (optional - used to report over MQTT temperature on board)
* GPIO5 - D1 - I2C SCL
* GPIO4 - D2 - I2C SDA
* A0 - Analog input for microphone or another analog device.

***

![ESP32 D1](https://github.com/srg74/WLED-wemos-shield/blob/master/resources/Images/ESP32_d1.jpeg)

For ESP32 based boards:
* GPIO17 - Default button (or CLK for APA102)
* GPIO16 - Default LED out (DI for APA102 strip)
* GPIO18 - IR receiver or optional button
* GPIO19 - Relay
* GPIO23 - Dallas temperature sensor (optional - used to report over MQTT temperature on board)
* GPIO22 - I2C SCL
* GPIO21 - I2C SDA
* GPIO36 - Analog input for microphone or another analog device.

***

Highly recommended board due to use of updated ESP32 module and updated design. Tested and appearing board is more snappy than rest of the ESP32 boards on market.<br><br>
![TwilightLord-ESP32 8MB(16MB)](https://github.com/srg74/WLED-wemos-shield/blob/master/resources/Images/wiki/TwilightLord-ESP32.png)

For <a href=https://www.tindie.com/products/twilightlord/twilightlord-esp32-16mb/>TwilightLord-ESP32</a> board:
* GPIO16 - Default button (or CLK for APA102)
* GPIO17 - Default LED out (DI for APA102 strip)
* GPIO18 - IR receiver or optional button
* GPIO19 - Relay
* GPIO23 - Dallas temperature sensor (optional - used to report over MQTT temperature on board)
* GPIO22 - I2C SCL
* GPIO21 - I2C SDA
* GPIO36 - Analog input for microphone or another analog device.

***

![LILYGO TTGO T7 V1.3 MINI 32 ESP32](https://github.com/srg74/WLED-wemos-shield/blob/master/resources/Images/Lilygo_TTGO_v1.3.jpeg)

For <a href=https://github.com/LilyGO/ESP32-MINI-32-V1.3>TTGO T7 V1.3 MINI 32 ESP32</a> board:
* GPIO16 - Default button (or CLK for APA102)
* GPIO17 - Default LED out (DI for APA102 strip)
* GPIO18 - IR receiver or optional button
* GPIO19 - Relay
* GPIO23 - Dallas temperature sensor (optional - used to report over MQTT temperature on board)
* GPIO22 - I2C SCL
* GPIO21 - I2C SDA
* GPIO36 - Analog input for microphone or another analog device.