# Optinal components
You can extend functionality of your shield with the following options:

## 1. Manual power selector with jumper. You can manually switch between 5V or 12V power supply and LEDs.
- Header: 3 pin male
- Jumper
- Capacitors: C4, C5
- DC DC Converter: PS1 (jumper select)

## 2. Temperature sensor
- Resistor: R7
- One wire temperature sensor: U1

## 3. I2C sensor (example: BME280 for temperature, humidity and pressure)
- Header: I2C (4 pin female)
- Resistor: R5, R6

## 4. I2C OLED display
- Header: I2C (4 pin female)
- Resistor: R5, R6
- OLED display

## 5. Button
- Momentary switch: SW1
- Resistor: R2 (see [Do I need R2?](https://github.com/srg74/WLED-wemos-shield/wiki/FAQ#do-i-need-r2))

## 6. Analog input [for sound reactive fork](https://github.com/atuline/WLED)
- Header: SOUND
- [add-on board](https://github.com/srg74/WLED-wemos-shield/tree/master/resources/Add-ons)

## 7. IR receiver.
- IR receiver: IR

## 8. Power led
- Power indicator LED
- Resistor: R4