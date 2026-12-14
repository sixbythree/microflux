# microFlux

A small connected sensor that counts people passing by. A Time-of-Flight sensor watches a doorway or hallway, an Arduino Nano 33 IoT sends each pass over MQTT, and an OLED and two LEDs on the case show what it is doing. Everything sits in a 3D-printed black PLA enclosure designed in Shapr3D.

Built in spring 2025 for Connected Devices at NYU ITP.

| Folder | What's in it |
| --- | --- |
| [firmware/microflux](firmware/microflux/) | The device sketch: reads a VL53L0X Time-of-Flight sensor and publishes `{"device": "TOF", "sensor": <mm>}` to an MQTT broker whenever someone is in range, and 0 once they've gone. Based on Tom Igoe's ArduinoMqttClient example. |
| [firmware/vl53l5cx_oled_test](firmware/vl53l5cx_oled_test/) | Bench test for the 8×8 VL53L5CX sensor used in the final build, printing distances to the OLED. |
| [docs](docs/) | Write-up ([typed](docs/writeup.md), [handwritten PDF](docs/microFlux.pdf)), fabrication update and a list of the build media. |
| hardware | Enclosure STL/SVG files and part models (coming). |
| [original](original/) | Build photos (`photos/`), renders (`renders/`), clips (`videos/`, 720p) and the sensor-grid GIF from spring 2025. |

## Running the firmware

1. Arduino IDE libraries: WiFiNINA, ArduinoMqttClient, Adafruit_VL53L0X (the test sketch also needs SparkFun_VL53L5CX, Adafruit_SSD1306, Adafruit_GFX).
2. Copy `firmware/microflux/arduino_secrets.example.h` to `arduino_secrets.h` and fill in your Wi-Fi and broker details.
3. Upload to a Nano 33 IoT.

By [Samuel Oge](https://samuel-oge.com). Shown here as portfolio work.
