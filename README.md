<div align="center">

<img src="docs/banner.png" alt="ESP32 micro-drone PCB" width="100%"/>

**A palm-sized quadcopter where the circuit board is also the airframe. ESP32, MPU-6050 motion sensor, USB-C LiPo charging and four brushed-motor channels on one 4-layer board.**

![KiCad](https://img.shields.io/badge/KiCad-9.0-314CB0?style=for-the-badge&logo=kicad&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-WROOM--32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Status](https://img.shields.io/badge/status-rev_A,_not_built_yet-f59e0b?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-22c55e?style=for-the-badge)

</div>

<p align="center">
<a href="https://kicanvas.org/?github=https://github.com/Prateek-elec/esp32-drone-flight-controller/blob/main/hardware/kicad/drone_esp32.kicad_pcb"><img src="https://img.shields.io/badge/View_PCB-in_browser-6E40C9?style=for-the-badge&logo=kicad&logoColor=white" alt="View PCB in browser"/></a>
<a href="https://kicanvas.org/?github=https://github.com/Prateek-elec/esp32-drone-flight-controller/blob/main/hardware/kicad/drone_esp32.kicad_sch"><img src="https://img.shields.io/badge/View-schematic-0E7490?style=for-the-badge&logo=kicad&logoColor=white" alt="View schematic in browser"/></a>
<a href="docs/schematic.pdf"><img src="https://img.shields.io/badge/Schematic-PDF-22C55E?style=for-the-badge" alt="Schematic PDF"/></a>
</p>

> [!WARNING]
> **Rev A is a design study. Please don't order it yet.** A review of the files found connection errors that stop it from working, and the v1.0 Gerbers have them too. They are listed in [Known issues](#known-issues), each with its fix.

## At a glance

| | |
|---|---|
| **Size** | About 99 × 99 mm, arms included |
| **Board** | 4 layers, 1.6 mm |
| **Battery** | Single-cell (1S) LiPo, charged over USB-C |
| **Motors** | 4 brushed (coreless) motors |
| **Control** | Wi-Fi or Bluetooth through the ESP32 (firmware not written yet) |
| **Expansion** | 4 servo signals, UART + I²C header |

## The idea

A small drone normally needs a frame, a flight controller and motor drivers. Here they are one PCB: the arms and motor mounts are cut from the same board that carries the electronics.

<p align="center"><img src="docs/images/pcb-layout.png" alt="ESP32 drone PCB layout with frame arms and motor mounts" width="75%"/><br/>
<sub>PCB layout. The hatched area is kept clear of copper so the ESP32 antenna can radiate.</sub></p>

## Main parts

| Block | Part | Job |
|---|---|---|
| MCU | **ESP32-WROOM-32** | Dual-core 240 MHz with Wi-Fi and Bluetooth |
| Motion sensor | **MPU-6050** | 6-axis gyro and accelerometer on I²C |
| Motor channels | 4 × **Si2319CDS** MOSFET + flyback diode | PWM from the ESP32 (needs a part change, see below) |
| Charger | **TP4056** | Charges the LiPo from USB-C, with charge and standby LEDs |
| 3.3 V supply | **MIC5219-3.3** | Low-dropout regulator, switched by the power switch |
| Power path | **AO3401A** | Switches between battery and USB power |
| USB | USB-C + **CH340C** | Programming and serial monitor |
| Controls | Boot and reset buttons, 3 status LEDs, battery-voltage input | |

<details><summary><b>Schematic</b></summary>

<img src="docs/images/schematic.png" alt="ESP32 drone schematic"/>

[Open the schematic as a PDF](docs/schematic.pdf)

</details>

## Known issues

Found by checking the netlist, the PCB file and the datasheets. **None are fixed in the files yet.**

| # | Problem in rev A | Fix for rev B |
|---|---|---|
| 1 | The regulator output (`+3.3V`) is a separate net from the `+3V3` rail that feeds the ESP32, MPU-6050 and CH340C, so they get no power | Join the two into one net |
| 2 | The positive motor terminals (J3–J6 pin 1) connect only to the flyback diode and capacitor, not to the battery | Connect them to the battery supply |
| 3 | Q2–Q5 are P-channel MOSFETs wired as low-side switches, so they can't turn the motors off properly | Use a logic-level N-channel part in SOT-23, such as AO3400A |
| 4 | The USB-C CC1 and CC2 pins are not connected, so many USB-C to USB-C chargers won't supply power | Add a 5.1 kΩ resistor to ground on each pin |
| 5 | The auto-reset circuit doesn't reach the ESP32 `EN` pin | Join `/EN` to the ESP32 `EN` net. Until then, use the boot and reset buttons |
| 6 | C2, on the regulator's bypass pin, is marked 470 µF | Change it to 470 pF |
| 7 | The frame outline has open ends, so 3D viewers show a plain square and a fab may reject it | Close the outline into one continuous shape |
| 8 | GPIO14 is shared by servo output 2 and the MPU-6050 interrupt | Move one of them to a free GPIO |

## Roadmap

- [x] Schematic and PCB layout with built-in frame
- [x] Design review of rev A
- [ ] Rev B with the fixes above
- [ ] Build, power-up and hover test
- [ ] Flight firmware and phone control

## Open it yourself

Install [KiCad 9](https://www.kicad.org/download/) or newer, then:

```bash
git clone https://github.com/Prateek-elec/esp32-drone-flight-controller.git
```

Open `hardware/kicad/drone_esp32.kicad_pro`. You can also use the buttons at the top to look at the board in your browser, with nothing to install.

## FAQ

<details><summary><b>Why make the PCB the frame?</b></summary>

It removes the separate frame and most of the wiring, so the whole DIY Wi-Fi drone is one board. The trade-off is that a hard crash can break the electronics too.

</details>

<details><summary><b>Can I build one today?</b></summary>

Not from rev A. It is useful now for learning how an ESP32 quadcopter board is laid out, or as a starting point for your own version.

</details>

<details><summary><b>Which firmware will it run?</b></summary>

None is included yet. The plan is to adapt ESP-Drone or write a custom PID loop. The pin map is in the schematic.

</details>

## Contributing

Layout reviews, fixes and firmware help are welcome: [open an issue](https://github.com/Prateek-elec/esp32-drone-flight-controller/issues).

## More projects

<table>
<tr>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/custom-flight-controller-pcb"><img src="https://raw.githubusercontent.com/Prateek-elec/custom-flight-controller-pcb/main/docs/banner.png" alt="STM32F405 flight controller"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/custom-flight-controller-pcb">STM32F405 flight controller</a></b></sub></td>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/elrs-receiver-pcb"><img src="https://raw.githubusercontent.com/Prateek-elec/elrs-receiver-pcb/main/docs/banner.png" alt="ExpressLRS receiver"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/elrs-receiver-pcb">ExpressLRS receiver</a></b></sub></td>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/usb-c-lipo-charger-pcb"><img src="https://raw.githubusercontent.com/Prateek-elec/usb-c-lipo-charger-pcb/main/docs/banner.png" alt="USB-C LiPo charger"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/usb-c-lipo-charger-pcb">USB-C LiPo charger</a></b></sub></td>
</tr>
</table>

## License

[MIT](LICENSE) © Prateek Sarkar

---

<p align="center">If this helped you, a ⭐ helps other builders find it.<br/>
Designed by <b>Prateek Sarkar</b>, freelance PCB designer. Have an idea or a problem to solve? <a href="mailto:prateeksarkar07@gmail.com?subject=PCB%20design%20enquiry">Tell me about it</a> · <a href="https://github.com/Prateek-elec">More projects</a></p>
