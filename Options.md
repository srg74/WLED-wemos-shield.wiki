# Optinal components
You can extend functionality of your shield with the following options:

## 1. Temperature sensor
- Resistor: R7
- One wire temperature sensor: DS18B20 (or DS18B20+)

## 2. I2C sensor (example: BME280 for temperature, humidity and pressure)
- Header: I2C (4 pin female)
- Resistor: R5, R6

## 3. I2C OLED display
- Header: I2C (4 pin female)
- Resistor: R5, R6
- OLED display

## 4. Buttons
### Default button
- Header: BT(D3) (2 pin male)
- Resistor: R2
### Extra button
- Header: D5 (2 pin male)
- Resistor: R1

## 5. Manual power selector with jumper. You can manually switch between 5V or 12V power supply and LEDs.
- Header: 3 pin male
- Capacitors: C4, C5
- DC DC Converter: PS1 VXO78-500

## 6. Automatic power selector. You can automatically switch 5V or 12V power supply and LEDs.
- No header. Short 12V position with permanent wire jumper.
- Capacitors: C4, C5
- DC DC Converter: PS1 MEZD74800A-B

## 7. Analog input [for sound reactive fork](https://github.com/atuline/WLED)
- Header analog