<div align="center">

<img src="docs/banner.png" alt="ESP32 Micro-Drone" width="100%"/>

**A palm-sized quadcopter where the circuit board doubles as the airframe: ESP32 brain, MPU-6050 IMU, USB-C LiPo charging and four onboard brushed-motor drivers, all designed in KiCad 9.**

![KiCad](https://img.shields.io/badge/KiCad-9.0-314CB0?style=for-the-badge&logo=kicad&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-WROOM--32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Status](https://img.shields.io/badge/status-layout%20complete-f59e0b?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-22c55e?style=for-the-badge)

</div>

---

<p align="center">
[![View PCB in browser](https://img.shields.io/badge/View_PCB-in_browser-6E40C9?style=for-the-badge&logo=kicad&logoColor=white)](https://kicanvas.org/?github=https://github.com/Prateek-elec/esp32-drone-flight-controller/blob/main/hardware/kicad/drone_esp32.kicad_pcb)
[![View schematic](https://img.shields.io/badge/View-schematic-0E7490?style=for-the-badge&logo=kicad&logoColor=white)](https://kicanvas.org/?github=https://github.com/Prateek-elec/esp32-drone-flight-controller/blob/main/hardware/kicad/drone_esp32.kicad_sch)
[![Download Gerbers](https://img.shields.io/badge/Download-Gerbers_v1.0-22C55E?style=for-the-badge&logo=github)](https://github.com/Prateek-elec/esp32-drone-flight-controller/releases/tag/v1.0)
</p>

## Highlights

- 🪶 **The PCB is the frame:** arms, motor mounts and electronics in one board.
- 📶 **Fly it from your phone:** ESP32 Wi-Fi and Bluetooth built in.
- 🔋 **Charge over USB-C:** onboard single-cell LiPo charger.
- 🛠️ **One board, four motors, done:** MOSFET drivers for brushed motors included.

## The idea

No separate frame, flight controller or ESCs: the arms, motor mounts and electronics are one PCB. Plug in a 1S LiPo and four brushed motors, then fly it over Wi-Fi or Bluetooth from a phone or a second ESP32.

## Hardware at a glance

| Block | Part | Notes |
|---|---|---|
| MCU | **ESP32-WROOM-32** | Dual-core 240 MHz, Wi-Fi + Bluetooth, antenna keep-out respected |
| IMU | **MPU-6050** | 6-axis gyro + accel on I²C |
| Motor drivers | 4× **SI2319CDS** MOSFET channels + flyback diodes | One per brushed motor, PWM from the ESP32 |
| Charging | **TP4056** | Single-cell LiPo charging from USB-C, with charge / standby LEDs |
| 3.3 V | **MIC5219-3.3** LDO | |
| Protection | **AO3401A** P-MOSFET | Reverse-polarity / power-path on the battery |
| USB | USB-C + **CH340C** | Native USB-to-UART with auto-reset, so it flashes straight from Arduino IDE / ESP-IDF |
| I/O | 4 servo outputs, UART + I²C header, battery-voltage ADC, power switch, RST + BOOT buttons, 3 status LEDs | |

## Design files

<table>
<tr>
<td width="50%"><img src="docs/images/schematic.png" alt="Schematic"/><br/><sub><b>Schematic</b> (<a href="docs/schematic.pdf">PDF</a>)</sub></td>
<td width="50%"><img src="docs/images/pcb-layout.png" alt="PCB layout with integrated frame arms"/><br/><sub><b>PCB layout</b>, with the frame outline and antenna keep-out zone</sub></td>
</tr>
</table>

## Open it yourself

1. Install [KiCad 9](https://www.kicad.org/download/).
2. Clone the repo:
   ```bash
   git clone https://github.com/Prateek-elec/esp32-drone-flight-controller.git
   ```
3. Open `hardware/kicad/drone_esp32.kicad_pro`.

## Repository layout

```text
hardware/kicad/   KiCad project (.kicad_pro / .kicad_sch / .kicad_pcb)
docs/             Schematic PDF and images used in this README
```

## Roadmap

- [x] Schematic
- [x] PCB layout with integrated frame
- [ ] Gerbers + BOM for ordering
- [ ] Bring-up and hover test
- [ ] Firmware (ESP-Drone / custom PID loop) and phone control

## Applications

- Build a palm-size Wi-Fi drone from one PCB
- Learning flight control: IMU reading, PID loops, motor PWM
- Student and workshop drone kit

## FAQ

<details><summary><b>Why make the PCB the frame?</b></summary>

It removes the frame, cuts weight and makes the whole drone one board you can order.

</details>

<details><summary><b>How is it controlled?</b></summary>

The ESP32 can be flown over Wi-Fi from a phone or PC app.

</details>

## Related searches

If you were looking for any of these, you are in the right place: **ESP32 drone PCB** · **PCB frame quadcopter** · **ESP-drone** · **brushed micro quad** · **DIY Wi-Fi drone** · **MPU6050 drone**.


## Contributing

Ideas, layout reviews and firmware help are welcome: [open an issue](https://github.com/Prateek-elec/esp32-drone-flight-controller/issues).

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

<div align="center">

### Found this useful?

**Drop a ⭐ so more builders find it, and share it with someone who'd build one.**

[![Share on X](https://img.shields.io/badge/share%20on-X-000000?style=for-the-badge&logo=x&logoColor=white)](https://twitter.com/intent/tweet?text=A%20drone%20where%20the%20PCB%20IS%20the%20frame%20%F0%9F%9A%81&url=https%3A%2F%2Fgithub.com%2FPrateek-elec%2Fesp32-drone-flight-controller)
[![Share on LinkedIn](https://img.shields.io/badge/share%20on-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2FPrateek-elec%2Fesp32-drone-flight-controller)
[![Follow](https://img.shields.io/badge/follow-@Prateek--elec-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Prateek-elec)

Designed by Prateek Sarkar, freelance PCB designer · [Need a board like this? Get in touch](mailto:prateeksarkar07@gmail.com?subject=PCB%20design%20enquiry) · [More projects](https://github.com/Prateek-elec)

</div>
