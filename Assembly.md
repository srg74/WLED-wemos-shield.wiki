### PCB with parts
![Wemos shield set](https://github.com/srg74/WLED-wemos-shield/blob/master/resources/Images/Wemos_set.jpg)

***
## Attention! Board contain multiple possible variants. Choose variant regarding your needs and type of LED's you using.

1. Solder all passive low profile elements including level shifter first.

![Step 1](https://github.com/srg74/WLED-wemos-shield/blob/master/resources/Images/Assembly_1.jpg)

***

2. Solder all headers, power led and PTC fuse.

![Step 2](https://github.com/srg74/WLED-wemos-shield/blob/master/resources/Images/Assembly_2.jpg)

***

3. Solder electrolytic capacitors, transistor, Dallas sensor and buck power converter.

![Step 3](https://github.com/srg74/WLED-wemos-shield/blob/master/resources/Images/Assembly_3.jpg)

***

4. Before solder relay remove pin according to picture below:

![Step 4](https://github.com/srg74/WLED-wemos-shield/blob/master/resources/Images/Assembly_4.jpg)

4a. Solder relay to PCB.

![Step 4a](https://github.com/srg74/WLED-wemos-shield/blob/master/resources/Images/Assembly_4a.jpg)

***

5. Add good amount of solder to traces shown in red. For more Amps to flow thru. Solder screw terminals.

![Step 5](https://github.com/srg74/WLED-wemos-shield/blob/master/resources/Images/Assembly_5.jpg)

***

6. Solder prolonged headers to OLED display and add kapton tape to the back of OLED PCB.

![Step 6](https://github.com/srg74/WLED-wemos-shield/blob/master/resources/Images/Assembly_6.jpg)

***

7. Load <a href=https://github.com/srg74/WLED-wemos-shield/tree/master/resources/Firmware>Firmware</a> according to your choice of development board. Turn power ON and ....

![Step 7](https://github.com/srg74/WLED-wemos-shield/blob/master/resources/Images/Assembly_7.jpg)

- Hello, hello :)

![Step 8](https://github.com/srg74/WLED-wemos-shield/blob/master/resources/Images/Assembly_8.jpg)

***

### Variants:

1. 5V LED strip or pixel with only DATA input.
* Do not solder parts circled on picture for this variant and solder a jumper to voltage selector instead of header. Resistor R1 is not on board and header BT(D5).

![Variant 1](https://github.com/srg74/WLED-wemos-shield/blob/master/resources/Images/Variant_1.jpg)

***

2. 5V LED strip with DATA and CLK inputs.
* Do not solder parts circled on picture for this variant and solder a jumper to voltage selector instead of header. Resistor R2 is not on board, trace on cut pad must be removed. For button use header BT(D5) instead of header BT(D3).

![Variant 2](https://github.com/srg74/WLED-wemos-shield/blob/master/resources/Images/Variant_2.jpg)

***

3. 12V LED strip or pixel with only DATA input.
* Do not solder parts circled on picture for this variant.

![Variant 3](https://github.com/srg74/WLED-wemos-shield/blob/master/resources/Images/Variant_3.jpg)

***

4. It's always an option. You can strip down board to bare minimum and use only necessary parts :) Enjoy!