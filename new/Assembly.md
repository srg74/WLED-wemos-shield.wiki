This instruction will guide you through a assembly process.<br>
All references and part types can be found in [BOM](https://github.com/srg74/WLED-wemos-shield/blob/master/resources/BOM.pdf) (Bill Off Materials)

# Minimal configuration for usage with 5V power supply and 5V Addressable LEDs:

## 1. Solder jumpers
- Jumpers have to be soldered first according to chosen configuration.<br>
| Jumper name | Description |
| ----------- | ----------- |
| IO1-IO3 | Let you choose D2 output, GPIO1 or GPIO3 |
| IO15 | Let you choose if your output 15 is shifted or not |
| IO15-1 | Must be solderedif  output 15 is shifted |
| IO14 | Let you choose if your output 14 is shifted or not |
| IO14-1 | Must be solderedif  output 14 is shifted |
| J-R2 | If sodered bypass resistor R2 |
| J-R1 | If resistor R1 must be used |

![Jumpers example](https://github.com/srg74/WLED-wemos-shield/blob/master/resources/Images/wiki/solder-jumper.jpg)

## 2. Level shifter and passive low profile elements
- First solder components with low profile.
- Level shifter (**LV1**)
- Check correct orientation (notch of the level shifter must be alined with silk screen on board)
- Solder resistors **R3**
- Diodes **D1** and **D2**;
- Check orientation with markings on PCB.
- Solder capacitor **C1**;

![Step 1](https://github.com/srg74/WLED-wemos-shield/blob/master/resources/Images/wiki/step1.jpg)
## 3. Headers and PTC fuse
- Two headers **H1** and **H2**
- Now solder the fuse holder (**F1**)
- Next PTC fuse (**F2**)
***

<a href="https://ibb.co/XbmPWPt"><img src="https://i.ibb.co/XbmPWPt/IMG-20201211-205841.jpg" alt="IMG-20201211-205841" border="0"></a>
## 4. transistor, electrolytic capacitors, buck power converter and sensor

- Solder the transistor **Q1** (put it like the template on the pcb)

<a href="https://ibb.co/25b5k7k"><img src="https://i.ibb.co/25b5k7k/IMG-20201211-211255.jpg" alt="IMG-20201211-211255" border="0"></a>
<a href="https://ibb.co/qyBmmWh"><img src="https://i.ibb.co/4mW44YC/IMG-20200628-171315-01-01.jpg" alt="IMG-20200628-171315-01-01" border="0" align="right" width=200></a>
- And now the capacitors **C6** and **C2** (pay attention at + and -)

<a href="https://ibb.co/41QjcnM"><img src="https://i.ibb.co/41QjcnM/IMG-20201211-212207.jpg" alt="IMG-20201211-212207" border="0"></a>

### **Options:**<br>
1. **PS1** (jumper select)
2. **U1**
3. **I2C sensor**
4. **OLED display**
5. **SW1**
7. **IR**

## 4. relay, terminal blocks

- Solder relay to PCB (**K1**)

- Finally solder the screw terminal blocks **X1** and **X2**

<a href="https://ibb.co/ncT1Lct"><img src="https://i.ibb.co/ncT1Lct/IMG-20201211-220229.jpg" alt="IMG-20201211-220229" border="0"></a>

## 5. add solder to traces
Add good amount of solder to traces shown in red. For more Amps to flow through.

<a href="https://ibb.co/QHKxkLm"><img src="https://i.ibb.co/QHKxkLm/serg.png" alt="serg" border="0"></a>

# Fuse and power selector

Now put a fuse into the fuse holder.
If you have a [add-on board](https://github.com/srg74/WLED-wemos-shield/tree/master/resources/Add-ons), you can now put it in.
Before you put the jumper on the power selector, do the next step of the wiki first.

**NEXT STEP:** [Check](https://github.com/srg74/WLED-wemos-shield/wiki/Check)