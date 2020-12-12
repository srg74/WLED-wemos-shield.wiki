# 👋 Welcome to the WLED Wemos board shield wiki!

## ➡️ How to start?

1. Choose [options](https://github.com/srg74/WLED-wemos-shield/wiki/Options) that are suitable for you<br><br>
_You can also go on without choosing an option but then you only have [bare minimum](https://github.com/srg74/WLED-wemos-shield/wiki/Bare-minimum) functionality<br>**See:** [What can I do with bare minimum?](https://github.com/srg74/WLED-wemos-shield/wiki/FAQ#what-can-i-do-with-bare-minimum)_

2. [Order PCB](https://github.com/srg74/WLED-wemos-shield/wiki/PCB-orders)

3. Order all [parts](https://github.com/srg74/WLED-wemos-shield/wiki/Order-components) you need

3. [Assemble](https://github.com/srg74/WLED-wemos-shield/wiki/Assembly) all components to the PCB

4. [Check](https://github.com/srg74/WLED-wemos-shield/wiki/Check) if everything is working fine

6. Flash [Firmware](https://github.com/srg74/WLED-wemos-shield/wiki/Firmware) for D1 mini or ESP32 mini. Or compile from <a href=https://github.com/srg74/WLED/tree/WLED_wemos_shield>source in PlatformIO</a>

6. _Optionally:_ Put your stuff in a [enclosure](https://github.com/srg74/WLED-wemos-shield/wiki/Enclosures)

If you need help with something or have questions feel free to [ask](https://github.com/srg74/WLED-wemos-shield/issues).

ℹ️ This guide was made for WLED-wemos-shield **v1.5** / **v1.51**. If you use another version please keep in mind that there could be some differences.



## 🚀 Overview

<a href="https://ibb.co/RBZ1NLL"><img src="https://i.ibb.co/LJbMr44/IMG-20201211-221958.jpg" alt="IMG-20201211-221958" border="0"></a>

![Wemos shield set](https://github.com/srg74/WLED-wemos-shield/blob/master/resources/Images/Wemos_set.jpg)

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
For Wemos D1 mini board:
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

For ESP32 D1 board:
* GPIO17 - Default button (or CLK for APA102)
* GPIO16 - Default LED out (DI for APA102 strip)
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