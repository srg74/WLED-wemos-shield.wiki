# Possible assembly variants

## 1. Bare minimum 5V power supply and 5V LEDs

### Parts need to be installed (follow schematic v1.0):

- Headers: H1, H2 (8 pin female), BT(D3) (2 pin male) for power button;
- Resistor: R3;
- Capacitors: C1, C2, C6;
- Diodes: D1, D2;
- Mosfet; Q1;
- Fuse holder with fuse: F1;
- PTC fuse: F2;
- Relay: K1;
- Terminal connectors: X1, 2 (can be combined 2+4, 3+3 or 6 positions).

Tip: Instead of using header for voltage selector, solder bare wire jumper from terminal 1 to terminal 2.

## 2. Same as above with temperature sensor, 5V power supply and 5V LEDs

### Parts need to be installed (follow schematic v1.0):

- Headers: H1, H2 (8 pin female), BT(D3) (2 pin male) for power button;
- Resistors: R3, R7;
- Capacitors: C1, C2, C6;
- Diodes: D1, D2;
- Mosfet; Q1;
- Fuse holder with fuse: F1;
- PTC fuse: F2;
- Relay: K1;
- Terminal connectors: X1, 2 (can be combined 2+4, 3+3 or 6 positions).
- One wire temperature sensor: DS18B20 (or DS18B20+).

## 3. Without temperature sensor but with BME280 sensor (temperature, humidity and pressure) or OLED display,  5V power supply and 5V LEDs

### Parts need to be installed (follow schematic v1.0):

- Headers: H1, H2 (8 pin female),  BT(D3) (2 pin male) for power button, I2C (4 pin female);
- Resistors: R3, R5, R6, R7;
- Capacitors: C1, C2, C6;
- Diodes: D1, D2;
- Mosfet; Q1;
- Fuse holder with fuse: F1;
- PTC fuse: F2;
- Relay: K1;
- Terminal connectors: X1, 2 (can be combined 2+4, 3+3 or 6 positions).
- I2C sensor: BME280 (or it can be replaced with different I2C sensors).

## 4. 12V power supply and 12V LEDs, or 5V power supply and 5V LEDs. No sensors. No button.

### Parts need to be installed (follow schematic v1.0):

- Headers: H1, H2 (8 pin female),  BT(D3) (2 pin male) for power button;
- Resistors: R1, R3;
- Capacitors: C1, C2, C4, C5, C6;
- Diodes: D1, D2;
- Mosfet; Q1;
- Fuse holder with fuse: F1;
- PTC fuse: F2;
- Relay: K1;
- DC DC Converter: PS1
- Terminal connectors: X1, 2 (can be combined 2+4, 3+3 or 6 positions).

## 5. Full assembly
### Will give you possibility to use 5V or 12V power supply and 5V or 12V LEDs, variety of I2C devices, additional pin (GPIO5-D5) and analog input for sound reactive setup.