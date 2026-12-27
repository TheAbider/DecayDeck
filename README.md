<p align="center">
  <img src=".github/assets/banner.png" alt="DecayDeck" width="100%">
</p>
<p align="center">
  <strong>Two Geiger tubes, one touchscreen, and a board drawn entirely in code.</strong>
</p>
<p align="center">
  A radiation meter that fits in one hand, open from the schematic down to the last resistor.
</p>
<p align="center">
  <a href="#status">Status</a> &bull;
  <a href="#how-it-works">How It Works</a> &bull;
  <a href="#v4-hardware">Hardware</a> &bull;
  <a href="docs/assembly.md">Build One</a> &bull;
  <a href="#safety">Safety</a>
</p>
<p align="center">
  <a href="hardware/v4"><img alt="Hardware v4" src="https://img.shields.io/badge/hardware-v4-6f42c1"></a>
  <img alt="ESP32-S3" src="https://img.shields.io/badge/ESP32--S3-E7352C?logo=espressif&logoColor=white">
  <a href="hardware/v4/sim"><img alt="Simulated in ngspice" src="https://img.shields.io/badge/simulated%20in-ngspice-0a7bbb"></a>
  <img alt="License MIT" src="https://img.shields.io/badge/license-MIT-green">
</p>

---

DecayDeck has two tubes because one can't do it all: an **STS-5** picks up everyday background, beta, and gamma, and an **SI-3BG** keeps counting in fields that would swamp it. You read both on a 2.8 inch touchscreen, and every count can click, blink, or buzz.

The whole board is a set of Python scripts. They draw the schematic, place the parts, run the 400 volt traces, and then check the very files the factory gets.

![The v4 board, drawn from its factory files](docs/images/board.png)

## Status

> [!NOTE]
> The v4 board is designed and checked, but the firmware in this repo is still the one for v3. It doesn't match v4's pins, so don't flash it onto a v4 board.

| Part | Where it stands |
|---|---|
| **v4 hardware** | Designed and checked: no design rule errors, every connection verified against the real copper, every pinout against its datasheet. The factory files are in [`hardware/v4/fab/2026-10-25`](hardware/v4/fab/2026-10-25), with the [order settings](hardware/v4/README.md#ordering-jlcpcb-one-order). |
| **Schematic** | Drawn to be read by people, on one A1 sheet ([`sch_pretty.py`](hardware/v4/sch_pretty.py)), and compared with the design pin for pin. |
| **Simulation** | The 400 V supply and the tube pulses in ngspice, built from the same design ([how](hardware/v4/sim), [results](hardware/v4/sim/results.md)). |
| **Firmware** | Next. The code in [`firmware/`](firmware) is for v3. |
| **Case** | After the firmware: 3D-printed, shaped around the board and the tubes. |

## How It Works

```mermaid
---
config:
  look: classic
  theme: base
  htmlLabels: false
  flowchart: {wrappingWidth: 900, padding: 16, diagramPadding: 10, nodeSpacing: 30, rankSpacing: 42}
  themeVariables: {primaryColor: "#1b2733", primaryTextColor: "#e6edf3", primaryBorderColor: "#3fb68b", lineColor: "#7d8794", clusterBkg: "#8b949e1f", clusterBorder: "#8b949e80", titleColor: "#737d88", edgeLabelBackground: "#303a46"}
  themeCSS: ".node rect, .cluster rect {rx: 8px; ry: 8px} .edgeLabel rect, .edgeLabel .background {opacity: 1; fill: #303a46; rx: 5px} .edgeLabel text, .edgeLabel tspan {fill: #e6edf3; font-size: 14px} .cluster-label text, .cluster-label tspan {font-weight: 600}"
---
flowchart TB
    USB["USB-C"] --> CHARGE["Charger<br/>runs and charges at once"]
    CELL["LiPo battery"] <--> CHARGE
    CHARGE --> RAIL["3.3 V supply"]
    RAIL --> HV["400 V supply<br/>regulated in hardware"]
    RAIL --> SENSORS["Sensors and clock<br/>air, light, motion, time"]
    HV --> BETA["STS-5 tube<br/>beta and gamma"]
    HV --> GAMMA["SI-3BG tube<br/>strong gamma"]
    BETA --> MCU["ESP32-S3<br/>counts every pulse in hardware"]
    GAMMA --> MCU
    SENSORS --> MCU
    MCU --> SCREEN["Touchscreen"]
    MCU --> FEEL["Buzzer, light, vibration"]
    MCU --> OUT["microSD and WiFi"]
```

A Geiger tube needs about 400 volts to work. DecayDeck makes that from the battery, and the part that holds it at 400 is a comparator, not the software, so a crash can't make the voltage run away. Each particle a tube catches becomes one clean pulse, and the ESP32's pulse counters add them up without the software having to keep pace.

## v4 Hardware

- **MCU:** ESP32-S3-WROOM-1-N16R2: 16 MB flash, 2 MB PSRAM, WiFi + BLE, native USB.
- **Display:** Adafruit 2090, a 2.8" 320×240 ILI9341 with FT6206 capacitive touch and microSD. It plugs into two
  headers with no jumpers; its IM pins are tied for SPI mode on the board.
- **Tubes:**
  - STS-5 (beta/gamma) with a 9.4 MΩ anode resistor, and SI-3BG (high-dose gamma) with 4.4 MΩ.
  - Both are cathode-sensed, and their pulses go to hardware counters (PCNT).
  - The tubes mount in the case's left bay.
- **High voltage:**
  - A boost plus voltage doubler (FMMT458, 1 mH, US1M diodes) gives about 400 V.
  - Regulation is in hardware: a TLV7011 comparator gates the drive, so a firmware hang can't run the HV away.
  - The set point is a PWM reference with a hardware ceiling of 436 V.
  - SMAJ440A clamp; a bleeder empties the HV in about 2 s.
- **Power:**
  - BQ24075 power path: it runs and charges at the same time, at 0.81 A.
  - TPS63802 buck-boost to 3.38 V.
  - Soft-power latch: the POWER button or USB turns it on, and firmware holds it on.
  - Reverse-battery P-FET, and a MAX17048 fuel gauge.
- **USB-C:** 5 V sink with CC sensing, so firmware can see how much current the charger offers. ESD protection.
- **Sensors:** BME280 (temperature, humidity, pressure), RV-3032-C7 temperature-compensated RTC kept alive by the
  LiPo, LIS2DH12 accelerometer, OPT3001 ambient light.
- **Feedback:** magnetic buzzer, vibration motor, WS2812B RGB LED, red charge LED, three side buttons (POWER, A/BOOT, B).
- **PCB:** 66 × 111 mm, 4 layers (inner GND and 3V3 planes), all parts on one side. JLCPCB assembles it.

The design is code. [`hardware/v4/design.py`](hardware/v4/design.py) is the netlist, and the scripts next to it build the EasyEDA Pro project from it and check it: placement, display fit, design rules, connections, clearances, and the factory files. [`hardware/v4/README.md`](hardware/v4/README.md) has the design details, the steps, the review results, and what's left.

## What the Simulation Found

![The same 400 volts for a fifth of the current](docs/images/supply-current.png)

Most hobby Geiger counters make their high voltage with the same circuit: a small 400 V transistor (FMMT458, MPSA44) switching a one millihenry coil. Simulated with the transistor fitted to its datasheet, its slow turn-off decides how much current the supply wastes.

**Short, fast pulses burn most of the coil's energy in the transistor.** At 10 kHz and 10 µs the supply took 6.5 mA for the same 400 V that 2 kHz and 40 µs made from 1.6 mA.

**A stiffer base drive pulls the leftover charge out faster.** Changing the base resistor from 330 Ω to 150 Ω brought it down to 1.3 mA.

The simulations ([`hardware/v4/sim`](hardware/v4/sim)) build their circuit from [`design.py`](hardware/v4/design.py) and run on the free ngspice. To try your own values, change them there.

## Firmware Goals

- Dose rate from both tubes (counts per minute and µSv/h) with dead-time correction, plus a total dose.
- A touch interface (LVGL): live rate, history graph, alarms, settings.
- High voltage set point and monitoring, with the hardware regulator as the safety net.
- Click, light, and vibration on counts and alarms.
- Logging to microSD, with the time from the built-in clock.
- A dashboard over WiFi, with a JSON API.
- Battery level from the fuel gauge, and a way to charge while switched off.

## Project Layout

```
hardware/v4/            v4 board, designed as code (EasyEDA Pro)
  design.py             netlist: the source of truth
  README.md             design notes, pipeline, review results, ordering settings
  fab/2026-10-25/       Gerber zip, BOM and pick-and-place for JLCPCB
  sim/                  ngspice benches for the HV supply and the tube pulse chain
  *.py                  build / check / export scripts (pipeline in the v4 README)
docs/
  pinout.md             v4 GPIO map, display headers, I²C addresses, off-board pads
  assembly.md           ordering, what to build by hand, first power-on, HV safety
hardware/schematic-guide.md   v4 schematic, block by block
firmware/               v3 firmware (PlatformIO); being rewritten for v4
```

## Safety

> [!CAUTION]
> The tube supply runs at about 400 V DC. The current is tiny, but it can still give you a sharp shock and damage things.

- Don't touch the high-voltage area (the upper left of the board, under the display) or the tube pads while it's on.
- The high-voltage capacitors empty themselves in about 2 seconds after power-off.
- The tubes' anode pads carry the full voltage through their anode resistors.

[`docs/assembly.md`](docs/assembly.md) covers handling and the first power-on.

DecayDeck is a hobby project. Don't rely on it for your safety or anyone else's.

## License

MIT. See [LICENSE](LICENSE).
