# Arduino-DHT11-Temperature-Monitoring-System

Arduino Temperature Monitoring System using a DHT11 temperature and humidity sensor. Demonstrates sensor interfacing, variable declaration, and serial communication using Arduino Uno.

## Project Description

This project demonstrates a simple temperature monitoring system using a DHT11 sensor connected to an Arduino Uno.

The DHT11 sensor measures the surrounding temperature and sends the temperature readings to the Arduino. The Arduino processes the sensor data and displays the temperature values on the Serial Monitor.

The project uses the DHT library, variables, `float` data types, and serial communication functions.

## Components Required

- Arduino Uno
- DHT11 Temperature and Humidity Sensor
- Jumper Wires
- Breadboard (optional)

## Pin Configuration

| **DHT11 Sensor Pin** | **Arduino Pin** |
| -------------------- | --------------- |
| VCC                  | 5V              |
| DATA                 | D8              |
| GND                  | GND             |

## Working Principle

**Temperature Measurement:**

- The DHT11 sensor is connected to digital pin 8 of the Arduino Uno.
- The Arduino initializes the sensor using `dht.begin()`.
- The sensor measures the surrounding temperature.
- The `readTemperature()` function reads the temperature value.
- The temperature is stored in a floating-point variable named `t`.
- The temperature value is displayed on the Serial Monitor.
- The process repeats every 5 seconds.

## Arduino Code

```cpp
#include "DHT.h"

#define DHTPIN 8
#define DHTTYPE DHT11

DHT dht(DHTPIN, DHTTYPE);

void setup() {
  Serial.begin(9600);
  dht.begin();
}

void loop() {
  float t = dht.readTemperature();

  Serial.print("TEMP:");
  Serial.print(t);
  Serial.println("*C");

  delay(5000);
}
```

## Output

The temperature readings are displayed on the Arduino Serial Monitor at a baud rate of 9600.

**Example Output:**

```text
TEMP:28.00*C
TEMP:28.00*C
TEMP:29.00*C
TEMP:29.00*C
```

*The temperature values shown above are examples. Actual readings depend on the surrounding environment.*

## Timing

- Temperature Reading Interval: 5000 milliseconds (5 seconds)
- Serial Communication Baud Rate: 9600 bits per second

## Learning Outcomes

- Understanding temperature sensor interfacing.
- Learning how to connect a DHT11 sensor to Arduino.
- Understanding serial communication using `Serial.begin()`.
- Learning how to read sensor values using `readTemperature()`.
- Understanding the use of `Serial.print()` and `Serial.println()`.
