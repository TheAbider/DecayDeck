# DecayDeck

Handheld Geiger counter with two tubes, an ESP32-S3, and a 2.8" touchscreen. The STS-5 tube picks up background, beta, and gamma. The SI-3BG is for strong fields that would swamp the STS-5.

**Not done yet.** The v4 board is designed and checked, but it hasn't been built. The firmware in this repo is for v3 and doesn't match v4's pins, so don't flash it onto a v4 board. The case comes after the firmware.

<picture>
  <source media="(max-width: 600px)" srcset="docs/images/board-phone.png">
  <img alt="The v4 board from above, drawn from its factory files: the socket for the touchscreen, three side buttons, the pads for the vibration motor and the two Geiger tubes, the 3.3 V and 400 V supplies, the ESP32-S3, USB-C, the battery, the buzzer, and the air and light sensors" src="docs/images/board.png">
</picture>

## Hardware

| Part | What |
|---|---|
| MCU | ESP32-S3-WROOM-1-N16R2 |
| Display | Adafruit 2090: 2.8", 320x240, capacitive touch, microSD |
| Tubes | STS-5 and SI-3BG, each on its own hardware pulse counter |
| Tube supply | About 400 V from a boost converter and a voltage doubler. A comparator regulates it, so a firmware crash can't make it run away. The hardware ceiling is 436 V. |
| Power | LiPo and USB-C. BQ24075 power path (it runs while charging), TPS63802 buck-boost, MAX17048 fuel gauge |
| Sensors | BME280 (temperature, humidity, pressure), RV-3032-C7 clock, LIS2DH12 accelerometer, OPT3001 light sensor |
| Outputs | Buzzer, vibration motor, RGB LED, three side buttons |
| Board | 66 x 111 mm, 4 layers, all parts on one side, assembled by JLCPCB |

The board is designed in Python. [`design.py`](hardware/v4/design.py) is the netlist, and the scripts next to it draw the schematic, place the parts, route the 400 V copper, and check the factory files. The [v4 page](hardware/v4/README.md) has the details, the review results, and the order settings.

## The 400 V supply

Most hobby Geiger counters make their high voltage with a small 400 V transistor (FMMT458 or MPSA44) switching a 1 mH coil. The transistor turns off slowly, so short pulses lose most of the coil's energy in it. Simulated in ngspice, for the same 400 V:

| Drive | Current from 3.3 V |
|---|---:|
| 10 kHz, 10 µs pulses, 330 Ω base resistor | 6.5 mA |
| 2 kHz, 40 µs pulses, 330 Ω base resistor | 1.6 mA |
| 2 kHz, 40 µs pulses, 150 Ω base resistor (used here) | 1.3 mA |

The [simulations](hardware/v4/sim) are built from `design.py`, so you can change a value and run them again.

## Where things are

- [`hardware/v4`](hardware/v4): the board, its scripts, simulations, and [factory files](hardware/v4/fab/2026-10-25)
- [`hardware/schematic-guide.md`](hardware/schematic-guide.md): the schematic, block by block
- [`docs/pinout.md`](docs/pinout.md): pins, display headers, I²C addresses, tube and motor pads
- [`docs/assembly.md`](docs/assembly.md): ordering, building, first power-on
- [`firmware`](firmware): the old v3 firmware (PlatformIO)

The v4 firmware will show the dose rate and total dose, keep a history, sound alarms, log to microSD, and have a dashboard over WiFi.

## Safety

> [!CAUTION]
> The tube supply runs at about 400 V DC. The current is tiny, but it can still give you a sharp shock and damage things.

- Don't touch the high-voltage area (the upper left of the board, under the display) or the tube pads while it's on.
- After power-off it takes about 2 seconds to drain.

This is a hobby project. Don't rely on it for your safety or anyone else's.

MIT license.
