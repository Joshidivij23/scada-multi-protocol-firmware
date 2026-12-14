# SCADA Multi-Protocol Firmware: a dual-MCU bench prototype

Firmware written during an embedded systems internship at Tata Elxsi for a Phase 1 bench prototype of a SCADA
(Supervisory Control and Data Acquisition) system, aimed at oil & gas field monitoring.

An **Adafruit Grand Central M4 Express** (silkscreen: "Metro M4 Grand Central"; ATSAMD51P20, 120 MHz Arm Cortex-M4) reads field signals, and an **ESP32**
handles connectivity: Wi-Fi, BLE, MQTT and a local web control panel.

**14** sketches · **2** boards · **5** protocols exercised (I2C, UART, Wi-Fi, BLE, MQTT)

**Status: Phase 1 bench prototype.** Built and tested on a lab bench during the internship. It was never deployed to a
live facility or run in production. Latency looked roughly sub-second on the bench, but it was not measured, so don't
read that as a benchmark.

## Architecture

```mermaid
flowchart LR
  subgraph FIELD["Field signals"]
    P["Pressure switch"]
  end
  subgraph M4["Grand Central M4 Express"]
    M4F["metro_scada_final.ino<br/>adafruit_p_high.ino<br/>code_for_adafruitm4.ino"]
  end
  subgraph ESP["ESP32"]
    EF["esp32_scada_final.ino<br/>code_for_esp32_paired_w_adafruit_m4.ino"]
    NET["Wi-Fi · BLE · MQTT · web panel<br/>(standalone sketches)"]
  end
  P -->|digital input D2| M4F
  PC["PC serial console<br/>(CLI test commands)"] -->|USB serial| M4F
  M4F -->|"data pulse (GPIO)"| EF
  M4F -.->|"serial handshake (see note)"| EF
  NET -->|MQTT| BROKER["Public MQTT broker<br/>broker.hivemq.com"]
  NET -->|BLE notify| PHONE["Phone / BLE client"]
```

Each sketch is a separate test of one piece, not part of a single combined firmware image.

## Wiring: main pressure-alert pair

For `metro_scada_final.ino` (Grand Central) + `esp32_scada_final.ino` (ESP32), from the pin numbers in the code:

```mermaid
flowchart LR
  PS["Pressure switch OUT"] -->|D2| GC["Grand Central M4"]
  GC -->|"D3 → GPIO3"| E["ESP32"]
  E -->|GPIO2| LED["Status LED"]
  GC ---|GND| E
```

- Both boards use 3.3 V logic, so the data line can be wired directly. Share a ground.
- **Pin note:** on most ESP32 dev boards GPIO3 is also the UART0 RX pin used by `Serial` (USB). The sketch starts
  `Serial` and reads GPIO3 as an input, which can clash. Moving the data line to a free GPIO is the safer choice.

## File map

| File | Board | Protocol / role | What it does |
|---|---|---|---|
| `metro_scada_final.ino` | Grand Central M4 | Digital I/O, serial | Reads the pressure switch on D2, prints "pressure high", and pulses D3 to the ESP32 when a serial command arrives |
| `esp32_scada_final.ino` | ESP32 | Digital I/O | Watches the data pin from the Grand Central and flashes a status LED |
| `code_for_adafruitm4.ino` | Grand Central M4 | UART (see note) | Sends a sensor value and waits for the ESP32 to echo it back |
| `code_for_esp32_paired_w_adafruit_m4.ino` | ESP32 | UART | Receives a signal code (low battery, pressure high/low, SCADA input), blinks a pattern for each, and echoes it back |
| `adafruit_p_high.ino` | Grand Central M4 | I2C master | Sends "pressure high" to I2C address 8 and requests a 1-byte reply |
| `blempu9250.ino` | ESP32 | BLE, I2C | Reads the MPU9250's temperature over I2C and notifies it over a BLE characteristic |
| `connect_to_a_wifi.ino` | ESP32 | Wi-Fi | Station-mode connect, then a network scan |
| `connect_to_a_wifi_with_rssi.ino` | ESP32 | Wi-Fi | Connect with a static IP, report RSSI, scan |
| `esp32sta.ino` | ESP32 | Wi-Fi | Minimal connect test that prints the IP |
| `scan_wifi.ino` | ESP32 | Wi-Fi | Network scanner |
| `esp32ws.ino` | ESP32 | Wi-Fi, web server | Browser panel to toggle two outputs (dark theme) |
| `web_server_esp32.ino` | ESP32 | Wi-Fi, web server | Same panel, light/green theme |
| `ledwesp32mqtt.ino` | ESP32 | MQTT | Subscribes to a topic and switches an LED on ON/OFF |
| `mqtt_broker_temp.ino` | ESP32 | MQTT, single-wire (DHT11) | Publishes DHT11 temperature and humidity as JSON |

## Dependencies

- ESP32 Arduino core: `WiFi.h`, `BLEDevice`, `BLEUtils`, `BLEServer`, `BLE2902`
- [PubSubClient](https://github.com/knolleary/pubsubclient) for MQTT
- `Wire.h` for I2C (Arduino core)
- `Adafruit_Sensor` and `DHT` (Adafruit) for the DHT11
- `Adafruit_MPU9250`: a **third-party** library (not an official Adafruit product) that plugs into Adafruit's Unified
  Sensor framework

## Setup

All Wi-Fi and MQTT credentials are placeholders (`ssidhere`, `passwordhere`, `your_MQTT_USERNAME`,
`your_MQTT_PASSWORD`). Put your own in before flashing, and don't commit them.

## Known limitations

This is bench-prototype code, not production firmware.

- **Serial vs UART pins.** The Grand Central sketches use `Serial`, which on SAMD51 boards is the USB port, not the
  TX/RX pins. That suits the main pair, where test commands are typed into a serial console (CLI) on a PC and the
  board-to-board link is a single GPIO line. The echo handshake in `code_for_adafruitm4.ino` would need `Serial1` to
  run over wires between the boards.
- **I2C pair is one-sided.** `adafruit_p_high.ino` is the I2C master; the matching ESP32 I2C slave sketch is not in this
  repo.
- **Blocking waits.** The serial handshakes wait forever for a reply, with no timeout or retry.
- **No reconnection backoff** for Wi-Fi or MQTT beyond simple retry loops.
- **BLE temperature formula** (`(t - 21) * 1.8 + 32`) has not been checked against the MPU9250 datasheet.
- `esp32ws.ino` and `web_server_esp32.ino` are two design iterations of the same control panel, kept on purpose.

## Background

Built during an internship at Tata Elxsi (Industrial Design and Visualization group), under the supervision of Prabu
Appunu. All 14 sketches were written solo; I was the only firmware author on this project.

In 2026 I tidied this repo with help from an AI assistant (Claude): this README and diagrams, using one board name
throughout (the silkscreen reads "Metro M4 Grand Central"; Adafruit sells it as the Grand Central M4 Express, a
different board from the smaller Metro M4 Express), replacing a leftover MQTT login with placeholders, and
adding a missing `#include <BLE2902.h>`.

## License

[MIT](LICENSE)
