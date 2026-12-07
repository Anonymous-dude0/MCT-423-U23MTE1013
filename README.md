# Arduino Button–LED Control and Two-Arduino Strobe Communication

**Author:** Lawal Mohammad Lawal (U23MTE1013)
**Department:** Mechatronics Engineering, Air Force Institute of Technology (AFIT), Kaduna
**Tools:** Arduino IDE 2.3.10, Proteus (simulation), Arduino UNO (ATmega328P)

This repository contains two Arduino mini-projects that I simulated in Proteus.

1. **Button and LED control**: one Arduino UNO, four push buttons and four LEDs.
2. **Transfer and Receive**: two Arduino UNO boards. The first (Transfer) reads four buttons and sends a 2-bit command to the second (Receive), which switches four LEDs.

## Repository structure

```
.
├── Button_and_led/
│   └── Button_and_led.ino
├── Transfer/
│   └── Transfer.ino
├── Receive/
│   └── Receive.ino
├── Report/
│   └── Arduino_Button_LED_Report.docx
└── README.md
```

(Arduino IDE needs each `.ino` file inside a folder with the same name.)

---

## Project 1: Button and LED control

### Connections

| Component | Arduino pin | Notes |
|---|---|---|
| Button 1 | D7 | `INPUT_PULLUP`, other side to GND |
| Button 2 | D6 | `INPUT_PULLUP`, other side to GND |
| Button 3 | D5 | `INPUT_PULLUP`, other side to GND |
| Button 4 | D4 | `INPUT_PULLUP`, other side to GND |
| LED 1 (D1) | D8 | cathode to GND |
| LED 2 (D2) | D9 | cathode to GND |
| LED 3 (D3) | D10 | cathode to GND |
| LED 4 (D4) | D11 | cathode to GND |

### How it works

The buttons use the internal pull-up resistors, so a pin reads `HIGH` when the button is released and `LOW` when it is pressed. `loop()` reads all four buttons and uses an `if / else if` chain:

| Button pressed | LED result |
|---|---|
| Button 1 | All four LEDs ON |
| Button 2 | First two LEDs ON, last two OFF |
| Button 3 | Last two LEDs ON, first two OFF |
| Button 4 | All LEDs OFF |

---

## Project 2: Transfer and Receive (two Arduinos)

The two boards are linked by **2 data lines and 1 strobe line**. The transmitter puts a 2-bit command on the data lines, waits 5 ms for the lines to settle, then pulses the strobe HIGH for 20 ms. The receiver acts only when it sees the strobe go HIGH, reads the two data bits and switches the LEDs.

### Connections

**Transfer (transmitter)**

| Function | Arduino pin |
|---|---|
| Buttons 1–4 | D2, D3, D4, D5 (`INPUT_PULLUP`, other side to GND) |
| Data bit 0 (`dataPin0`) | D8 |
| Data bit 1 (`dataPin1`) | D9 |
| Strobe (`strobePin`) | D10 |

**Receive (receiver)**

| Function | Arduino pin |
|---|---|
| Strobe (`strobePin`) | D2 (from Transfer D10) |
| Data bit 0 (`dataPin0`) | D3 (from Transfer D8) |
| Data bit 1 (`dataPin1`) | D4 (from Transfer D9) |
| LEDs 1–4 (`ledPins`) | D5, D6, D7, D8 |

Connect the grounds of the two boards together.

### Command table

| Button | `command` | `bit1 bit0` | Receiver action |
|---|---|---|---|
| 1 | 1 | `01` | All four LEDs ON |
| 2 | 2 | `10` | First two LEDs ON |
| 3 | 3 | `11` | Last two LEDs ON |
| 4 | 0 | `00` | All LEDs OFF |

The transmitter encodes the command with `command & 1` (bit 0) and `(command >> 1) & 1` (bit 1). The receiver rebuilds it with `(bit1 << 1) | bit0`.

---

## How to run

1. Open each `.ino` file in Arduino IDE and click **Verify** to compile.
2. In Arduino IDE use **Sketch → Export Compiled Binary** to get the `.hex` file.
3. In Proteus, build the circuit as in the tables above. Double-click each Arduino and set **Program File** to the matching `.hex` file (Button_and_led for Project 1; Transfer on the first board and Receive on the second for Project 2).
4. Press **Play** and click the buttons to see the LEDs respond.

## Simulation results

Screenshots of every LED state, together with the code screenshots and an explanation of each step, are in `Report/Arduino_Button_LED_Report.docx`.

## Notes

- `Receive.ino` prints "First two LEDs ON" for command 1 even though all four LEDs turn on. The message could be changed to "All LEDs ON".
- `laststrobestate` in `Receive.ino` is never updated, so the receiver repeats the action for as long as the strobe stays HIGH (20 ms). The LED result is the same, but adding `laststrobestate = strobestate;` at the end of `loop()` gives a true single-trigger edge detect.
