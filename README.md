# Throttle-by-Wire (TBW) — Autonomous Throttle Control

This repository contains the TBW project files supplied in `TBW_26.zip`, organized into source-code, data, and documentation folders.

## Project scope represented by this upload

The supplied files describe an Arduino UNO-based throttle controller using an MCP2515 CAN interface and MCP4725 I2C DAC, wheel-speed feedback, and a Jetson-side Python controller that combines TBW and BBW commands on one SocketCAN interface.

> **Hardware/version note:** These files represent the Arduino UNO + MCP2515 + MCP4725 implementation. They do not contain the newer ESP32-WROOM-32 / MCP602 implementation discussed separately. Do not treat this repository snapshot as documentation or firmware for that newer hardware revision.

## Repository layout

- `firmware/arduino/ArduinoCode.ino` — basic CAN-to-DAC throttle command sketch.
- `firmware/arduino/ArduinoCodeForJetsonUserInput.ino` — throttle command and wheel-speed feedback sketch.
- `jetson/JetsonPythonCode_TBW.py` — Jetson AEB test controller for TBW + BBW on shared CAN.
- `data/decoded_speed.csv` — decoded speed log supplied with the project.
- `docs/PROJECT_NOTES.md` — file inventory, CAN map, and validation cautions.

## CAN messages in the supplied code

| CAN ID | Direction | Meaning | Payload |
|---|---|---|---|
| 0x100 | Jetson → TBW Arduino | Throttle command | Byte 0 = 0–100 percent |
| 0x3F5 | TBW Arduino → bus/radar | Wheel speed | Byte 0 = LSB, Byte 1 = MSB; raw value scaled by 0.01 km/h |
| 0x200 | Jetson → BBW Arduino | Brake command | Byte 0 = 0–100 percent |
| 0x201 | Jetson → BBW Arduino | Brake emergency stop | Byte 0 = 0x01 |
| 0x202 | Jetson → BBW Arduino | Brake heartbeat | Byte 0 = 0x01 |
| 0x101 | Jetson → TBW Arduino | Throttle emergency stop | **Unverified by the supplied TBW Arduino sketches** |
| 0x102 | Jetson → TBW Arduino | Throttle heartbeat | **Unverified by the supplied TBW Arduino sketches** |

## Safety and validation status

- The Jetson script itself explicitly marks TBW CAN IDs `0x101` and `0x102` as unverified on the Arduino side.
- The supplied Arduino sketches listen for throttle command `0x100`; they do not implement the TBW emergency-stop frame `0x101` or heartbeat frame `0x102`.
- The advanced Arduino sketch returns its DAC target to `IDLE_DAC` after a 500 ms throttle-command timeout. The basic sketch sets its target DAC to zero after 500 ms.
- The shared CAN bus means a bus/interface fault can affect both brake and throttle command delivery.
- This repository is a source snapshot, not evidence of vehicle-level safety validation. Bench-test with the drive wheels safely unloaded and verify the actual controller's safe-state behavior before any vehicle operation.

## Jetson setup

The Python controller requires `python-can` and a configured SocketCAN interface. The supplied script uses `can1` at 500 kbit/s:

```bash
pip3 install python-can
sudo ip link set can1 down
sudo ip link set can1 type can bitrate 500000
sudo ip link set can1 up
python3 jetson/JetsonPythonCode_TBW.py
```

These commands assume the CAN adapter is actually registered as `can1`; confirm the interface name on the Jetson before running.

## Data

The supplied CSV contains 1,588 rows and four columns: `Byte0`, `Byte1`, `Raw`, and `Speed_kmph`. It is preserved as provided.

## Important

No claim is made that the code has been tested against the current vehicle hardware. Review pin assignments, DAC scaling, controller input range, CAN termination, message timing, and fail-safe behavior against the exact hardware revision before use.
