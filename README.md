# ESP_Distance

An Arduino sketch for a NodeMCU (ESP8266) that reads distance from an **HC-SR04** ultrasonic sensor and prints it to the serial monitor.

## Hardware

| HC-SR04 | NodeMCU |
|---------|---------|
| Trig | D1 |
| Echo | D2, through a logic level shifter |
| VCC | 5 V (separate supply recommended) |
| GND | GND |

The HC-SR04 runs at 5 V and its Echo output is 5 V. Use a level shifter or divider before the ESP8266 input. The 3.3 V HC-SR04+ variant can be wired directly, but it can be unreliable.

## How it works

Every 250 ms the sketch sends a 10 µs trigger pulse, times the echo with `pulseIn()`, takes two readings 200 ms apart and averages them, then prints the result at 115200 baud.

> **Note:** the formula `(duration / 2) / 29.1 * 0.393701` converts the result to **inches**, but the serial output labels it `cm`. Remove the `* 0.393701` to get centimetres.

## Build

Open `ESP_Distance.ino` in the Arduino IDE with the ESP8266 board package installed, select NodeMCU, and upload. No extra libraries are needed.

See also [ESP_DistanceNEOPixel](https://github.com/merlinmb/ESP_DistanceNEOPixel), which shows the distance on a NeoPixel bar.
