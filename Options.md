# Optinal components
You can extend your shiled with the following options.

## 1. Temperature sensor
- Resistor: R7
- One wire temperature sensor: DS18B20 (or DS18B20+)

### Compatibility:
- ✅ Everything

## 2. BME280 sensor (temperature, humidity and pressure)
- Header: I2C (4 pin female)
- Resistor: R5, R6, R7
- I2C sensor: BME280 (or it can be replaced with different I2C sensors)

### Compatibility:
- ❌ 3. OLED display

## 3. OLED display
- Header: I2C (4 pin female)
- Resistor: R5, R6, R7
- OLED display

### Compatibility:
- ❌ 2. BME280 sensor

## 4. Button
- Header: BT(D3) (2 pin male)
- Resistor: R1

### Compatibility:
- ✅ Everything

## 5. Manual power selector
- Header: 3 pin male
- Capacitors: C4, C5
- DC DC Converter: PS1

### Compatibility:
- ❌ 6. Automatic power selector

## 6. Automatic power selector
- Header: 3 pin male
- Capacitors: C4, C5
- DC DC Converter: PS2

### Compatibility:
- ❌ 5. Manual power selector

## 7. Sound reactivity
