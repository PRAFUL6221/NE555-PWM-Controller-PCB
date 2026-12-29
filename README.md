# NE555 PWM Controller PCB

![NE555 PWM Controller 3D PCB View](NE555_PWM_Controller.png)

A two-layer Printed Circuit Board (PCB) design of an adjustable **NE555-based Pulse Width Modulation (PWM) controller** with an **IRFZ44N N-channel MOSFET** driver stage, designed and verified using **eSim** and **KiCad**.

## Overview

This circuit generates a variable duty-cycle PWM signal using a classic NE555 timer configured in astable mode with steering diodes. The output drives a power MOSFET through a gate resistor, making it suitable for DC motor speed control, LED dimming, and other low-to-medium power DC load-switching applications.

## Circuit Architecture

* **Astable Oscillator Stage (`X1` – LM555N):** Configured for adjustable duty-cycle PWM generation using steering diodes (`D1`, `D2` – 1N4148), timing resistors (`R1` – 1 kΩ, `R2` – 10 kΩ, `R3` – 10 kΩ), and timing capacitors (`C1` – 100 nF, `C2` – 10 nF).
* **Power & Status Indicator (`C3`, `D3`, `R5`):** A 100 µF bulk decoupling capacitor (`C3`) stabilizes the `eSim_VCC` rail, while a status LED (`D3`) with a 1 kΩ current-limiting resistor (`R5`) indicates power-on.
* **MOSFET Driver Output Stage (`M1` – IRFZ44N, `R4`, `U1`, `U2`):** The PWM signal switches the IRFZ44N MOSFET (`M1`) via a 220 Ω gate resistor (`R4`) to control external loads connected through the input/output ports (`U1`, `U2`).

## PCB Design Specifications

| Parameter | Specification |
| :--- | :--- |
| **Layers** | 2-Layer (`F.Cu` & `B.Cu`) |
| **Track Width** | 0.5 mm (19.69 mils) |
| **Ground Plane** | `eSim_GND` copper pour on `B.Cu` |
| **CAD Tools** | eSim & KiCad |
| **Fabrication Outputs** | Full 9-layer Gerbers (`.gbr`), job file (`.gbrjob`), and Excellon drill files (`.drl`) |

## Repository Structure

```text
NE555-PWM-Controller-PCB/
├── gerbers/                          # Fabrication-ready Gerber & Excellon drill files
├── NE555_PWM_Controller.kicad_pcb    # Final KiCad PCB layout
├── NE555_PWM_Controller.kicad_pro    # KiCad project file
├── NE555_PWM_Controller.kicad_sch    # KiCad schematic
├── NE555_PWM_Controller.net          # Generated netlist
├── NE555_PWM_Controller.proj         # eSim project file
├── NE555_PWM_Controller_PCB.pdf      # Exported color PCB layout PDF
├── NE555_PWM_Controller.png          # 3D board preview image
├── LICENSE                           # MIT License
└── README.md
'''

## How to Open & View
1. Clone or download this repository.

2. Open NE555_PWM_Controller.kicad_pro in KiCad to inspect the schematic and PCB layout.

3. To review manufacturing files directly, open the contents of the gerbers/ folder in KiCad Gerber Viewer (or any online Gerber viewer).

## License
This project is licensed under the MIT License.

Author: Praful Sagar Patil
