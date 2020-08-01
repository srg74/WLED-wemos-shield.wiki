This instruction will guide you through the steps to be taken. Below some chapters you find some information about the options. It always starts with `Options:`. There you find the components that also needs to be solderd to the PCB for your options. And if you are not sure about the name of a part, just look into the [BOM](https://github.com/srg74/WLED-wemos-shield/blob/master/resources/BOM.pdf).



## 1. level shifter and passive low profile elements
- At first solder the level shifter (**LV1**)
- Make sure you solder it the right way (you can orientate on the notch of the level shifter)

<a href="https://ibb.co/Vp7kCSH"><img src="https://i.ibb.co/Vp7kCSH/IMG-20200627-114212.jpg" alt="IMG-20200627-114212" border="0"></a>

- Now solder resistor **R3**

- And now the diodes **D1** and **D2**
- Make sure you put it the right way (you can orientate on template on the pcb)

<a href="https://ibb.co/6P90J8x"><img src="https://i.ibb.co/6P90J8x/IMG-20200628-135149.jpg" alt="IMG-20200628-135149" border="0"></a>

- Solder the capacitor **C1**

### **Options:**
1. **C4** and **C5**
2. **C4** and **C5**
3. **R7**
4. **R5, R6**
5. **R5, R6**
6. **R2** or **R1** | **See:** [6. Buttons](https://github.com/srg74/WLED-wemos-shield/wiki/Options#6-buttons)

## 2. PTC fuse, headers and power led

- First solder the PTC fuse (**F2**)

- Now solder the fuse holder (**F1**)

<a href="https://ibb.co/fnXLLX1"><img src="https://i.ibb.co/fnXLLX1/IMG-20200628-161244.jpg" alt="IMG-20200628-161244" border="0"></a>

- And now the two headers **H1** and **H2** 

- Optionally: Solder the power led

<a href="https://ibb.co/cgc8Cxb"><img src="https://i.ibb.co/cgc8Cxb/IMG-20200628-164618.jpg" alt="IMG-20200628-164618" border="0"></a>

### **Options:**<br>
0. -> Bare minimum: **Short 5V position**
1. **3 pin male**
2. **Short 12V position**
3.
4. **4 pin female**
5. **4 pin female**
6. **2 pin male**
7. **Header analog**

## 3. transistor, electrolytic capacitors, buck power converter and sensor

- Solder the transistor **Q1** (put it like the template on the pcb)

<a href="https://ibb.co/ykyhK4b"><img src="https://i.ibb.co/ykyhK4b/IMG-20200628-170005.jpg" alt="IMG-20200628-170005" border="0"></a>
<a href="https://ibb.co/qyBmmWh"><img src="https://i.ibb.co/4mW44YC/IMG-20200628-171315-01-01.jpg" alt="IMG-20200628-171315-01-01" border="0" align="right" width=200></a>
- And now the capacitors **C6** and **C2** (pay attention at + and -)

<a href="https://ibb.co/23347zd"><img src="https://i.ibb.co/23347zd/IMG-20200628-172735.jpg" alt="IMG-20200628-172735" border="0"></a>

### **Options:**<br>
1. **PS1** (jumper select)
2. **PS1** (auto select)
3. **DS18B20 (or DS18B20+)**
4. **I2C sensor**
5. **OLED display**

## 4. relay, terminal blocks

- Solder relay to PCB (**K1**)

- Finally solder the screw terminal blocks **X1** and **X2**

<a href="https://ibb.co/Zh8bq91"><img src="https://i.ibb.co/Zh8bq91/IMG-20200628-173759.jpg" alt="IMG-20200628-173759" border="0"></a>

## 5. add solder to traces
Add good amount of solder to traces shown in red. For more Amps to flow through.

<a href="https://ibb.co/7VqJBKh"><img src="https://i.ibb.co/7VqJBKh/Assembly-5.jpg" alt="Assembly-5" border="0"></a>

# Fuse and power selector

Now put a fuse into the fuse holder.
Before you put the jumper on the power selector, do the next step of the wiki first.

**NEXT STEP:** [Check](https://github.com/srg74/WLED-wemos-shield/wiki/Check)