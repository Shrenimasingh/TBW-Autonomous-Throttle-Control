# Project notes — source ZIP inspection

## Files supplied

The ZIP contained four files:

1. `ArduinoCode.docx`
2. `ArduinoCodeForJetsonUserInput.docx`
3. `JetsonPythonCode_TBW.docx`
4. `decoded_speed (1).csv`

The three Word documents contained source code. The code was extracted into text source files under `firmware/` and `jetson/`; the CSV was copied to `data/decoded_speed.csv`.

## Arduino implementation A — basic throttle

- Board comment: Arduino UNO.
- CAN controller: MCP2515, CS pin 10, 500 kbps, 8 MHz crystal.
- DAC: MCP4725, I2C address 0x60.
- Receives standard CAN ID 0x100; Byte 0 is throttle percent (0–100).
- Maps throttle percent to DAC counts 0–4095.
- Ramps DAC output by 2 counts per loop.
- Sets target DAC to zero after 500 ms without a received throttle command.

## Arduino implementation B — throttle and wheel-speed feedback

- Board comment: Arduino UNO / Mega.
- CAN receive ID 0x100; Byte 0 is throttle percent (0–100).
- CAN transmit ID 0x3F5; Byte 0 = LSB, Byte 1 = MSB, speed scale = 0.01 km/h.
- MCP2515: CS pin 10, 500 kbps, 8 MHz.
- MCP4725: I2C address 0x60.
- Speed input: digital pin 2, interrupt on rising edge.
- Pulses per revolution: 6.
- Wheel circumference: 1.88 m.
- Speed zero timeout: 1,000,000 microseconds.
- Speed filter alpha: 0.35.
- Throttle timeout: 500 ms.
- Speed transmit period: 100 ms.
- Idle DAC count: 655; maximum DAC count: 3440.

## Jetson implementation

The supplied Python program is an AEB test controller combining throttle-by-wire (TBW) and brake-by-wire (BBW) on one SocketCAN bus, `can1`, at 500 kbit/s. It sends throttle frames at 50 Hz and sends a BBW heartbeat every 0.15 seconds.

The document contained visible terminal-editor overlay text (`GNU nano 6.2` and `vehicle.py`) inside the code. Those overlay-only lines were removed from the extracted `.py` file. The resulting Python file passed Python syntax compilation; this does not verify runtime behavior, CAN connectivity, or actuator response.

## CAN identifiers from supplied source

| ID | Use |
|---|---|
| 0x100 | TBW throttle command |
| 0x101 | TBW emergency stop — marked unverified by Jetson source |
| 0x102 | TBW heartbeat — marked unverified by Jetson source |
| 0x200 | BBW brake command |
| 0x201 | BBW emergency stop |
| 0x202 | BBW heartbeat |
| 0x3F5 | Wheel-speed feedback |

## Known gaps / do not assume

- No ESP32-WROOM-32 firmware is present in the ZIP.
- No MCP602 op-amp circuit/firmware, SN65HVD230 interface code, or current ESP32 pin mapping is present.
- The supplied Arduino sketches use MCP4725, not MCP602.
- The two Arduino sketches are separate code variants and should not be combined without checking hardware wiring and expected idle behavior.
- The supplied Jetson script includes BBW functionality; this repository contains no BBW Arduino firmware.
- The Jetson script sends TBW 0x101 and 0x102 frames, but neither supplied TBW Arduino sketch handles those IDs. The source itself warns that these functions are unverified.
- The CSV is retained unchanged; its rows are decoded speed samples, not proof of calibrated speed accuracy.

## Recommended next addition

Add the latest ESP32-WROOM-32 + MCP602 source and its verified wiring notes as a clearly separate hardware revision. Do not overwrite or relabel the Arduino/MCP4725 files as ESP32 firmware.
