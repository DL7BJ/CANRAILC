# CBUS / VLCB RailCom Decoder

A modular RailCom decoder implementation for CBUS / VLCB systems based on Microchip PIC microcontrollers.
This project focuses on reliable RailCom reception, decoding, and integration into CBUS-compatible layouts.

---

## 🚆 Overview

This firmware enables a PIC-based node to:

* Receive and decode RailCom cutout data
* Extract locomotive addresses and feedback information
* Publish RailCom data onto the CBUS / VLCB network
* Operate as a flexible feedback or monitoring node in digital model railway systems

The design targets robustness in noisy DCC environments and aims to be easy to adapt for custom hardware.

---

## ✨ Features

* Full RailCom cutout detection (Channel 1 & 2)
* Support for 8-bit PIC18 microcontrollers
* CBUS / VLCB message integration
* Interrupt-driven decoding for precise timing
* Optional filtering and error detection
* Configurable node behavior via CBUS events

---

## 🧰 Hardware Requirements

* PIC18 microcontroller (e.g. PIC18Fxx family)
* DCC track signal input stage
* RailCom cutout detection circuit
  * External comparator
  * CAN transceiver (for CBUS)
  * Status LEDs for debugging
  * Optical isolated

---

## 🔌 Typical Use Cases

* RailCom occupancy detection
* Locomotive identification on track sections
* Feedback modules for CBUS layouts
* Diagnostic tools for DCC signal analysis

---

## 🛠️ Build Instructions

### Toolchain

* MPLAB X IDE or command line build
* XC8 compiler (v3.x or newer recommended)

### Build (MPLAB X)

1. Open the project in MPLAB X
2. Select the correct target device
3. Build the project
4. Program the generated `.hex` file to the PIC

---

## ⚙️ Configuration

Key configuration options include:

* Node number (CBUS / VLCB)
* CAN ID / event mapping
* RailCom timing parameters
* Input polarity and filtering

Configuration can be done:

* via source code constants
* or via CBUS event programming (depending on implementation)

---

## 🧪 Debugging

Recommended debugging methods:

* UART debug output (if available)
* Logic analyzer on DCC / RailCom lines
* CBUS traffic monitoring tools

---

## 📡 CBUS / VLCB Integration

The node communicates via CAN bus and follows CBUS / VLCB conventions:

* Event-based messaging
* Node identification and enumeration
* Standard CBUS frame formats

Compatible with typical CBUS command stations and tools.

---

## 📂 Project Structure

```
/src        → main firmware sources
/hardware   → schematics and hardware notes
/docs       → protocol and timing documentation
/tools      → helper scripts (optional)
```

---

## ⚠️ Limitations

* No full RailCom+ support (only basic RailCom)
* Dependent on precise timing and hardware quality
* PIC resource constraints (RAM / Flash)

---

Klar – hier ist ein sauberer, GitHub-typischer **License-Abschnitt** für deine README, passend zu **CC BY-NC-SA 4.0** mit Badge + offiziellen Icons:

## 📜 License

![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-lightgrey.svg)

This project is licensed under the
**Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License**.

You are free to:

* **Share** — copy and redistribute the material
* **Adapt** — remix, transform, and build upon the material

Under the following terms:

* **Attribution (BY)** — You must give appropriate credit
* **NonCommercial (NC)** — No commercial use
* **ShareAlike (SA)** — Derivatives must use the same license

Full license text:
[https://creativecommons.org/licenses/by-nc-sa/4.0/](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

### License Icons

![CC](https://mirrors.creativecommons.org/presskit/icons/cc.svg)
![BY](https://mirrors.creativecommons.org/presskit/icons/by.svg)
![NC](https://mirrors.creativecommons.org/presskit/icons/nc.svg)
![SA](https://mirrors.creativecommons.org/presskit/icons/sa.svg)

---

## 🤝 Contributing

Contributions are welcome:

* Bug reports
* Hardware adaptations
* Protocol improvements
* Documentation enhancements

Please open an issue or submit a pull request.

---

## 📬 Contact

For questions or discussions, use the GitHub issue tracker.

---

## 🔎 Notes

RailCom decoding on small microcontrollers requires tight timing and careful analog front-end design.
This project demonstrates a practical approach using widely available PIC devices.

---
⚖️ Trademarks

RailCom® is a registered trademark of Lenz Elektronik GmbH, Germany.

This project is not affiliated with, endorsed by, or approved by Lenz Elektronik GmbH.
All trademarks are the property of their respective owners.

The use of the term "RailCom" in this project is for descriptive and compatibility purposes only.

---
Enjoy hacking your layout 🚂

