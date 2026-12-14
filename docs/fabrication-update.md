
# Flux Project: Fabrication Update

## Overview
This update documents the most recent progress on the physical build of the Flux device — a compact unit that logs people count data using a Time-of-Flight sensor and sends it over MQTT. The focus here was on getting a stable stack-up of components, clean power delivery, and an enclosure that feels tight and intentional.

---

## 1. Perfboard Layout and Power Wiring

- **Microcontroller**: Arduino Nano 33 IoT
- **Power Input**: Standard DC barrel jack with red (VCC) and black (GND) wires soldered directly to the perfboard.
- **Build Notes**:
  - All wires were soldered and routed cleanly.
  - Heat-shrink was added around power lines for durability and short prevention.
  - The Nano was secured using header pins and sits snugly on top of the board.

![IMG_3558](../original/photos/IMG_3558.jpg)
![IMG_3564](../original/photos/IMG_3564.jpeg)
![IMG_3565](../original/photos/IMG_3565.jpeg)

---

## 2. Stack-Up and Test Mounting

- Used aluminum standoffs to elevate and separate the layers.
- The OLED display is mounted at the top, connected via headers.
- The setup now includes:
  - OLED with initial test message: `Hello, Sammy!`
  - LED indicators soldered and positioned
  - Clean separation between sensor wiring, power, and logic

![IMG_3587](../original/photos/IMG_3587.jpeg)
![IMG_3589](../original/photos/IMG_3589.jpeg)
![IMG_3595](../original/photos/IMG_3595.jpeg)

---

## 3. Enclosure and Final Assembly

- **Material**: Black PLA (3D-printed)
- **Design Considerations**:
  - Screen cutout aligned with OLED
  - LED holes for green (power) and yellow (activity)
  - Side ports for the sensor, USB, and barrel jack
- **Assembly**:
  - Everything mounts together using M2.5 screws and standoffs
  - Internal wiring stays tucked and organized

![IMG_3605](../original/photos/IMG_3605.jpeg)
![IMG_3629](../original/photos/IMG_3629.jpeg)
![IMG_3634](../original/photos/IMG_3634.jpeg)
![IMG_3636](../original/photos/IMG_3636.jpeg)

---

## 4. 3D Design Snapshot

- Created the enclosure model in **Shapr3D**
- Designed for modularity and tight alignment
- Ports are sized specifically for sensor aperture and connectors

![IMG_3564](../original/photos/IMG_3564.jpeg)

---

## Next Moves
- Mount the VL53L5CX sensor into the case
- Finalize the sensor logic and MQTT push
- Create a clear display output format for the screen

---

This update gets the device physically close to final form — compact, solid, and presentable. Logic tweaks and sensor tuning next.
