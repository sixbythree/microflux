# microFlux

A small connected sensor built to count the people on the ITP floor. A Time-of-Flight sensor watches the doorway, an Arduino Nano 33 IoT streams what it sees over MQTT to a web dashboard, and an OLED and two LEDs on the case show what it is doing. Direction (left to right or right to left) was worked out from the sensor's 8×8 grid; counting people was the next step and was not built. Everything sits in a 3D-printed black PLA enclosure designed in Shapr3D.

Built in spring 2025 for Connected Devices at NYU ITP.

| Folder | What's in it |
| --- | --- |
| [firmware/microflux](firmware/microflux/) | The final sketch (April 2025): reads all 64 zones of a VL53L5CX multizone Time-of-Flight sensor, marks low-confidence zones, shows the grid on the OLED and streams it over MQTT. |
| [firmware/vl53l0x_single_point](firmware/vl53l0x_single_point/) | The first version (March 2025): a single-point VL53L0X sensor publishing one distance over MQTT. It could not tell direction, which led to the switch. Based on Tom Igoe's ArduinoMqttClient example. |
| [firmware/vl53l5cx_oled_test](firmware/vl53l5cx_oled_test/) | Bench test for the VL53L5CX, printing distances to the OLED. |
| [dashboard](dashboard/) | The web dashboard in two versions (February and March 2025) with sample data. |
| [docs](docs/) | Write-up ([typed](docs/writeup.md), [handwritten PDF](docs/microFlux.pdf)), fabrication update and a list of the build media. |
| hardware | Enclosure STL/SVG files and part models (coming). |
| [original](original/) | Build photos (`photos/`), renders (`renders/`), clips (`videos/`, 720p) and the sensor-grid GIF from spring 2025. |

## Running the firmware

1. Arduino IDE libraries: WiFiNINA, ArduinoMqttClient, SparkFun_VL53L5CX, Adafruit_SSD1306, Adafruit_GFX (the first version needs Adafruit_VL53L0X instead of the SparkFun library).
2. In the sketch's folder, copy `arduino_secrets.example.h` to `arduino_secrets.h` and fill in your Wi-Fi and broker details.
3. Upload to a Nano 33 IoT.

By [Samuel Oge](https://samuel-oge.com). Shown here as portfolio work.
