# microFlux: write-up

Typed from Samuel's handwritten notes ([microFlux.pdf](microFlux.pdf), 14 Dec 2026). Spelling fixed; wording kept.

## Clear thinking

**This was the problem**

I enrolled in a course called Connected Devices that involved an overview of methods for connecting the physical world to networked applications. For my final project, I was interested in assessing the population flow of individuals that were present on the NYU ITP floor at any given time. Knowing the floor population at ITP would aid in assessing busy times or times where fewer people would be around, so it would be quiet and students could potentially get more work done or have a better chance of using the devices.

**This is how I approached it**

This was a two-part challenge. I had to first imagine how to track population flux with the available sensors. I also had to consider the size and format of the data I would continuously stream to my professor's server over the MQTT protocol. Next, from that server, I had to design and develop the web app that would display the data in a dashboard.

This project seemed straightforward but it proved complex due to the limited capabilities of the sensors I had available. So I had to skillfully decide definitions for the occurrences of movement my sensor recorded, which came first as serial readings off of an Arduino that were then converted to JSON and sent to the broker.

**This is my solution and why**

To know the items within a system one must be able to detect entry into a system and departures from it. Thus, my goal was to design a casing for the device I assembled that could be positioned at ITP's front door, that would then be able to detect movement.

**Reflection or evidence on the outcome**

At first I assumed a simple Time-of-Flight sensor would suffice. However, that sensor was only able to detect objects at short distances. Furthermore, the ToF sensor was unable to detect direction, so I was unable to determine individuals that were entering or departing. Initially, with the ToF sensor, I intended on defining increasing sensor readings as approaches and decreasing readings as departures. However, with the layout of the floor and the available locations for mounting the device, I was unable to successfully implement use of the ToF sensor for this project.

So I changed my sensor to a VL53L5CX ToF ranging sensor, which recorded a matrix of the optical data and provided me with directional data of objects going either right to left or left to right. The device was plugged in, powered over USB and a barrel jack, for continuous streaming. *(Corrected 14 Dec 2026: the handwritten notes said LiPo battery; the final build was not battery powered.)*

## Mastery of skills

**These are the processes I applied**

- TCP, MQTT network analysis
- Physical computing
- Web development and streaming
- Data modeling

**These are the tools I used**

- HTML / CSS / JS
- Arduino
- VL53L5CX ToF ranging sensor
- Shapr3D (CAD software)
- 3D printing

## Attention to detail

In this project I was able to produce a lightweight and inexpensive device capable of sensing directional movement. I learned of the effects that the limitations of available budget, technology, location and time have on technological solutions and innovation. I had to restrategize the approach of my solution to the problem statement after realizing that my initial sensor would not work. I also had to consider the limitations on the size of the data I could continuously stream, and which sensor provided data that was usable and small enough for approval.
