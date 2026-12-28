# TBW – Autonomous Throttle Control

Repository for the supplied Throttle-by-Wire (TBW) Arduino and Jetson code, plus decoded wheel-speed test data.

## Repository contents

```text
Arduino_UNO/
  ArduinoCode.ino
  ArduinoCodeForJetsonUserInput.ino
Jetson/
  JetsonPythonCode_TBW.py
Testing/
  decoded_speed.csv
docs/
  PROJECT_NOTES.md
```

## Current supplied implementation

The Arduino sketches use an MCP2515 CAN controller (500 kbit/s, 8 MHz crystal) and an MCP4725 DAC at I2C address `0x60`.

- CAN `0x100`: throttle percentage command from Jetson; byte 0 is 0–100%.
- CAN `0x3F5`: wheel-speed feedback from the second Arduino sketch; bytes 0–1 encode a raw value scaled by 0.01 km/h.
- The Jetson Python script uses SocketCAN channel `can1` at 500 kbit/s and combines TBW and BBW test commands.

## Dependencies

Arduino:
- MCP_CAN library compatible with the MCP2515 module
- Adafruit MCP4725 library

Jetson:
- Python 3
- `python-can`
- Linux SocketCAN configured for `can1` at 500000 bit/s

Example interface setup (adapt interface name and hardware to the actual adapter):

```bash
sudo ip link set can1 down
sudo ip link set can1 type can bitrate 500000
sudo ip link set can1 up
```

## Important safety limitation

The Jetson script sends TBW emergency-stop (`0x101`) and heartbeat (`0x102`) frames, but the supplied Arduino sketches do not implement those TBW message handlers. The Jetson source itself marks this as unverified. Do not treat those messages as a working emergency-stop or watchdog mechanism. Review `docs/PROJECT_NOTES.md` before bench testing.

This repository preserves the supplied implementation; it is not a safety certification or evidence of successful integrated vehicle testing.
