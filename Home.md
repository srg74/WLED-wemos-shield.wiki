# 👋 Welcome to the WLED Wemos board shield wiki!

## ➡️ How to start?

1. Choose a [variant](https://github.com/srg74/WLED-wemos-shield/wiki/Variants) that is suitable for you

2. [Order PCB](https://github.com/srg74/WLED-wemos-shield/wiki/PCB-orders)

3. Order all [parts](https://github.com/srg74/WLED-wemos-shield/wiki/Order-components) you need

3. [Assemble](https://github.com/srg74/WLED-wemos-shield/wiki/Assembly) all components to the PCB

4. [Check](https://github.com/srg74/WLED-wemos-shield/wiki/Check) if everything is working fine

6. Flash [Firmware](https://github.com/srg74/WLED-wemos-shield/wiki/Firmware) for D1 mini

6. _Optionally:_ Put your stuff in a [enclosure](https://github.com/srg74/WLED-wemos-shield/wiki/Enclosures)

If you need helf with something or have questions feel free to [ask](https://github.com/srg74/WLED-wemos-shield/issues).



## ℹ️ Overview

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
* GPIO0 - D3 - Default button
* GPIO2 - D4 - Default LED out (DI for APA102 strip)
* GPIO5 - D5 - Optional button (If APA102 is connected)
* GPIO12 - D6 - Relay
* GPIO13 - D7 - Dallas temperature sensor (optional - used to report over MQTT to HA temperature on board)
* GPIO3 - RX - (CLK for APA102 strip)
* A0 - Analog input for microphone or another analog device.

***

![ESP32 D1](https://github.com/srg74/WLED-wemos-shield/blob/master/resources/Images/ESP32_d1.jpeg)

For ESP32 D1 board (in testing):
* GPIO17 - Default button
* GPIO16 - Default LED out
* GPIO19 - Relay