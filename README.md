<p align="center">
  <a href="https://zeroerrata.eu"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/zeroerrata-logo-dark.png">
    <img src="images/zeroerrata-logo.png" alt="ZeroErrata" height="56">
  </picture></a>
</p>

<h1 align="center">BLE air-mouse presenter</h1>

<p align="center"><b>A slim Bluetooth LE presentation remote and air mouse: nRF52840, motion sensing, haptics, USB-C charging.</b></p>

<p align="center">
  <img alt="rev 2" src="https://img.shields.io/badge/release-rev%202-1f6feb">
  <img alt="KiCad 10" src="https://img.shields.io/badge/KiCad-10-314cb6">
  <img alt="CERN-OHL-P-2.0" src="https://img.shields.io/badge/licence-CERN--OHL--P--2.0-2ea44f">
  <img alt="4 layers" src="https://img.shields.io/badge/layers-4-555">
</p>

<p align="center"><img src="images/renders/hero_iso_1200.webp" alt="render" width="820"></p>

## About

A hand-held, battery-powered presentation remote that also works as an air mouse: next / previous slide, a virtual laser pointer or cursor driven by hand motion (gyroscope, accelerometer and magnetometer fusion), left click, haptic and RGB feedback. It connects to a computer over Bluetooth LE (HID) or over USB-C (HID and charging).

The board is a slim 84 x 19 mm stick with parts on both sides: the nRF52840 radio with a printed PCB antenna at the front end, USB-C at the back end, and a single-cell LiPo with a power-path charger.

## Features

- Nordic nRF52840 (Bluetooth LE 5, USB full-speed device, Cortex-M4F) in aQFN73, with a printed PCB antenna
- ST LSM6DSV32X 6-axis IMU with on-chip sensor fusion (SPI) and MEMSIC MMC5603NJ magnetometer (I2C)
- TI BQ21080 single-cell LiPo charger with power path, charged from USB-C
- 5 buttons: next, previous, pointer (hold for air motion), left click, mode / power
- RGB status LED and a coin vibration motor for feedback
- 4 layers with controlled impedance, parts on both sides, JLCPCB assembly; battery and motor wired by hand

## Specifications

| | |
|---|---|
| Board | 84.0 x 19.0 mm, 4 copper layers, 1.6 mm |
| Finish | ENIG |
| Parts | 67 |
| Release | rev 2, 2026-11-20 |
| Radio | Bluetooth LE 5 (nRF52840), printed PCB antenna |
| USB | USB-C, HID device and charging |
| Battery | single-cell LiPo, about 300 mAh (402040), with protection |
| Stackup | 4 layers, controlled impedance |

## Performance (simulated)

Predictions from the design data: a power budget per operating mode, a steady-state thermal model while charging, and a full-wave field simulation of the printed antenna on this board. Not measured.

| Use | Average battery current | Runtime on 300 mAh |
|---|---|---|
| Pointer / air mouse continuously | 1.96 mA | 5.4 days |
| Presentation (25 % pointer, 75 % slides) | 744 uA | 14.1 days |
| Working day (mostly idle and off) | 52 uA | 165 days |
| Idle, BLE link held | 44.5 uA | 187 days |
| Ship mode (storage) | 6.2 uA | 573 days |

- Charging at 150 mA: 0.46 W, board maximum 51.5 C at 25 C still air; charger junction 61 C.
- Printed antenna: radiation efficiency 54 % at 2.44 GHz. As built, with the matching network fitted as 0 ohm links, the match in the BLE band is poor (S11 about -2 to -4 dB); the best two-part tuning from standard values reaches about -8.8 dB. Tune the pi network on the first boards with a VNA.

## Renders

| Top | Bottom | Low |
|---|---|---|
| <img src="images/renders/top_1200.webp" width="300"> | <img src="images/renders/bottom_1200.webp" width="300"> | <img src="images/renders/low_1200.webp" width="300"> |

## Files

| Folder | Contents |
|---|---|
| [`kicad/`](kicad) | KiCad 10 project: schematic, board, design rules, project libraries |
| [`docs/`](docs) | [schematic.pdf](docs/schematic.pdf), [board_layers.pdf](docs/board_layers.pdf) |
| [`fabrication/`](fabrication) | Gerber and drill files (zip), bill of materials, pick-and-place |
| [`images/`](images) | renders and copper layer pictures |
| [`analysis/`](analysis) | simulation and analysis results: ems, esd, power, retpath, sparam, spice, thermal |

## Verification

- Printed antenna: full-wave field simulation (Smith chart, model) and the matching network cascade: see analysis/ems and analysis/sparam
- Circuit simulations: USB hot-plug, motor flyback, LED driver: see analysis/spice
- ESD current paths from the buttons and USB-C, return paths of the fast nets, power budget and thermal map while charging: see analysis/
- Every result is a prediction from design data; the board has not been measured unless stated.

## How to order

1. Upload `fabrication/gerbers_drill.zip` to your PCB fab; the stackup and finish are in the specifications above.
2. For assembly, use `fabrication/bom_jlcpcb.csv` and `fabrication/cpl_jlcpcb.csv` (JLCPCB format) or the KiCad-format `bom.csv` / `pos.csv`.
3. Check part stock and the footprints against the current data sheets before you order.

## Known issues

Found by the design review of this release; boards built from these files carry them:

- USB hot plug: the simulated VBUS overshoot reaches about 7.8 V at the nRF52840 VBUS pin (absolute maximum 5.8 V) for the first ring period when a live cable is plugged in. No rework is known for built boards; a later revision adds a 47 ohm series resistor into that pin.
- Antenna match: see the performance section; the matching network needs bench tuning.
- Reflow balance: twelve small parts on the ground pour (e.g. C11, C19, R1, R3) heat unevenly and may tombstone. Use a reflow profile with a 60-90 s soak at 150-180 C and inspect them.

## Notes

- The renders show the ZeroErrata house look (black solder mask); the released fabrication package specifies the fab's standard green mask. Choose the mask colour when you order.
- The firmware is not part of this repository.

## Licence

Released under the [CERN Open Hardware Licence Version 2 - Permissive](LICENSE) (CERN-OHL-P-2.0): use, modify, make and sell it, also commercially. Provided as is, without warranty.

---

<p align="center">
  Designed by <a href="https://zeroerrata.eu"><b>ZeroErrata</b></a>: PCB design, verified before it is ordered.<br>
  <a href="https://zeroerrata.eu">zeroerrata.eu</a> · <a href="mailto:hello@zeroerrata.eu">hello@zeroerrata.eu</a>
</p>
