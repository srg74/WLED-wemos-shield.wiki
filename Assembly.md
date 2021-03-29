This instruction will guide you through the steps to be taken. Below some chapters you find some information about the options. It always starts with `Options:`. There you find the components that also needs to be solderd to the PCB for your options. And if you are not sure about the name of a part, just look into the [BOM](https://github.com/srg74/WLED-wemos-shield/blob/master/resources/BOM.pdf).



## 1. level shifter and passive low profile elements
- At first solder the level shifter (**LV1**)
- Make sure you solder it the right way (you can orientate on the notch of the level shifter)

<a href="https://ibb.co/xFJpM5Q"><img src="https://i.ibb.co/xFJpM5Q/IMG-20201211-182439.jpg" alt="IMG-20201211-182439" border="0"></a>

- Now solder resistor **R3** an maybe also _**R2**_ (see [Do I need R2?](https://github.com/srg74/WLED-wemos-shield/wiki/FAQ#do-i-need-r2))

- And now the diodes **D1** and **D2**
- Make sure you put it the right way (you can orientate on template on the pcb)

- Solder the capacitor **C1**

<a href="https://ibb.co/xjG5DsM"><img src="https://i.ibb.co/xjG5DsM/IMG-20201211-194514.jpg" alt="IMG-20201211-194514" border="0"></a>

### **Options:**
1. **C4** and **C5**
2. **R7**
3. **R5, R6**
4. **R5, R6**
5. _**R1**_ (see [Do I need R1?](https://github.com/srg74/WLED-wemos-shield/wiki/FAQ#do-i-need-r1))
6.
7.
8. **R4**

## 2. PTC fuse, headers and power led

- First solder the PTC fuse (**F2**)

- Now solder the fuse holder (**F1**)

***

**Wemos D1 mini:**
- And now the two headers **H1** and **H2** 

**ESP32 mini:**
- And now the four headers **H1, H2, H3** and **H4** 

***

<a href="https://ibb.co/XbmPWPt"><img src="https://i.ibb.co/XbmPWPt/IMG-20201211-205841.jpg" alt="IMG-20201211-205841" border="0"></a>

### **Options:**<br>
0. -> Bare minimum: **Short 5V position**
1. **3 pin male**
2.
3. **I2C** (4 pin female)
4. **I2C** (4 pin female)
5. **2 pin male**
6. **SOUND**
7.
8. **Power indicator LED**

## 3. transistor, electrolytic capacitors, buck power converter and sensor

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