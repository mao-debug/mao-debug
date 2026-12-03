# Simao Andrade

**Electrical Engineering · UMass Amherst**

I build circuits and write the firmware that reads them. At Takeda, I worked on manufacturing automation and equipment data. Lately I’ve been working with ultrasonic sensors, exploring RF, and practicing algorithms in Python.

[Engineering portfolio](https://sfaengineeringportfolio.lovable.app/) · [LinkedIn](https://www.linkedin.com/in/andradesimao/) · [ColorStack](https://www.colorstack.org/) · [VIDI smart glasses](https://vidiai.us/)

[![VIDI timing sketch showing a brief trigger pulse followed by a longer echo pulse](assets/vidi-timing.svg)](https://vidiai.us/)

<details>
<summary>How does VIDI turn that pulse into a distance?</summary>

The ESP32 sends a 10 µs trigger pulse, then measures how long the sensor holds ECHO high. For example, a 2,000 µs echo corresponds to about 34 cm: sound travels roughly 0.0343 cm per microsecond, and the round trip covers twice the distance to the object. I trigger the left and right sensors in sequence to reduce crosstalk.

</details>

## On the bench

| Project | What I worked on |
| --- | --- |
| **VIDI · Assistive smart glasses** | Wired and soldered the sensor board. I used voltage dividers to bring the 5 V echo signals down to ESP32 logic levels, then wrote C++ firmware to trigger the two sensors in sequence and send paired readings to a Raspberry Pi over USB. [Project site](https://vidiai.us/) · [Code](https://github.com/mao-debug/HackUMass) |
| **SOCOM Ignite · Automotive electronics research** | Studied how vehicle electronic control units exchange messages in Linux simulations. I built a bench from salvaged automotive components to compare simulated behavior with hardware and researched how interference affects wireless CAN links. |
| **Active noise cancellation** | Built an op-amp circuit that inverted a microphone signal to reduce ambient sound. I modeled the circuit in LTspice, tuned it on an oscilloscope, and designed the enclosure in Fusion 360. |
| **RF spectrum analysis · In progress** | Built a two-way 2.4 GHz radio link with Arduino boards and nRF24L01+ transceivers over SPI. OLED displays show transmission activity, and I use a Raspberry Pi and Python for visualization. |
| **NeuroMaker Hand** | Programmed an Arduino Uno to drive the hand’s servos and mapped an infrared remote to hand movements. |
| **CD4007 · NMOS amplifier** | Built a common-source amplifier, measured its gate, drain, and source voltages, and compared the output at two input amplitudes to study gain compression. |

## LeetCode

I’m practicing in Python and working on explaining my approach out loud, from the first test case to the time and space complexity.

| Practice log | Problem | Pattern |
| --- | --- | --- |
| 01 | [1768 · Merge Strings Alternately](https://leetcode.com/problems/merge-strings-alternately/) | Strings · Two pointers |

---

Cape Verdean 🇨🇻 · NSBE member · Runner
