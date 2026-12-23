# Hybrid IoT Sensor Hub

Raspberry Pi and Arduino Nano sensor-acquisition prototype developed in connection with research under Professor Matthew Caesar at UIUC. Low-level sensor sampling runs on a microcontroller; a Python process aggregates telemetry, monitors local I/O and triggers event-driven camera captures on Linux.

<p align="center"><img src="https://raw.githubusercontent.com/jshivak-public/james-shivak-portfolio/main/public/projects/iot-sensor-hub/iot-demo-poster.webp" alt="Sensor hub hardware and live telemetry demonstration" width="760"></p>

[Engineering portfolio and hardware demo](https://james-shivak-portfolio.vercel.app)

## Architecture

```mermaid
flowchart LR
  MQ["MQ gas sensor"] --> Nano["Arduino Nano"]
  US["HC-SR04"] --> Nano
  BMP["BMP280"] --> Nano
  Nano --> OLED["SSD1306 display"]
  Nano -->|9600 baud UART| Pi["Raspberry Pi"]
  PIR["PIR motion"] --> Pi
  DHT["DHT11"] --> Pi
  IMU["MPU6050"] --> Pi
  Pi --> Console["Live telemetry table"]
  Pi --> Camera["Camera capture on motion edges"]
```

| Interface | Implementation |
|---|---|
| Nano analog input | MQ raw ADC value on A0 |
| Nano ultrasonic | TRIG D9, ECHO D2; 30 ms echo timeout |
| Nano I²C | BMP280 (0x76 or 0x77), 128 × 64 OLED (0x3C) |
| Nano → Pi UART | 9600 baud, `/dev/serial0`, newline-delimited key/value records |
| Pi GPIO | PIR on BCM 17; DHT11 on BCM 4 |
| Pi I²C | MPU6050 on bus 1, address 0x68 |
| Pi camera | `rpicam-still`, minimum 2 seconds between captures |

## Engineering decisions

- The Nano samples sensors and sends a record after each loop (500 ms delay plus acquisition/display time).
- A dedicated UART reader thread parses serial data and updates lock-protected state. The main loop snapshots the latest record and displays local and remote readings.
- PIR transitions start camera work on background threads; rate limiting prevents closely spaced capture attempts.
- Ultrasonic reads have a timeout; selected unavailable DHT/IMU fields render as `NA`. UART open failure returns from the reader thread, so a restart may be needed.
- The Pi's display loop sleeps two seconds between iterations. This is a best-effort Linux telemetry loop, not a hard real-time guarantee.

Example serial record (illustrative values):

```text
MQ=312 DIST_CM=47 TEMP_C=23.6 PRESS_PA=101325
```

## Getting started

### Arduino Nano

Open [nano_sensor_node.ino](nano_sensor_node.ino) in Arduino IDE, install Adafruit GFX, SSD1306 and BMP280 libraries (and their dependencies), select the correct Nano board/processor and upload. Confirm serial records at 9600 baud.

### Raspberry Pi

Enable UART and I²C in Raspberry Pi OS, confirm the serial console does not occupy the sensor UART, and verify the actual wiring and voltage compatibility before connecting. Use a suitable level translator where a 5 V device communicates with 3.3 V Pi GPIO; never drive a Pi GPIO with 5 V.

Install Python dependencies in an environment appropriate for your Pi OS:

```bash
python -m pip install pyserial gpiozero RPi.GPIO adafruit-circuitpython-dht smbus2
```

Install the Raspberry Pi camera tools if using the camera. Change `PHOTO_DIR` in [iot_hub.py](iot_hub.py) to a writable directory on your Pi (the repository currently contains a user-specific path). Check `SERIAL_PORT` and the GPIO/I²C mappings against your hardware, then run:

```bash
python iot_hub.py
```

## Repository layout

| File | Purpose |
|---|---|
| [nano_sensor_node.ino](nano_sensor_node.ino) | Sensor sampling, OLED output and UART encoding |
| [iot_hub.py](iot_hub.py) | Telemetry parsing, GPIO/I²C readers, camera callback and console output |

## Status

Hardware research prototype. The repository contains the two acquisition programs, not a complete wiring diagram, calibrated sensor dataset, or formal latency/reliability test report. The MQ output is a raw ADC reading, not a calibrated gas concentration.
