# ESP8266 UART-to-Wi-Fi Remote Analog Datalogger

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
[![Platform: ESP8266 / Arduino](https://img.shields.io/badge/Platform-ESP8266%20%2B%20Arduino-00979D.svg)](https://github.com/esp8266/Arduino)

Two-node embedded firmware prototype pairing an **analog acquisition sender** with an **ESP8266 Wi-Fi web server receiver** that plots incoming serial sensor bursts as a live auto-refreshing SVG waveform in any browser.

---

## Architecture

```text
┌───────────────────────────┐   UART (9600 baud)   ┌─────────────────────────────────┐
│  Sender Node (MCU / ADC)  │ ◄──── "START_OK" ─── │  ESP8266 Receiver & Web Server  │
│  Samples A0 (100 pts)     │ ─── "v0;v1;...;v99"► │  mDNS: http://esp8266.local/    │
└───────────────────────────┘                      │  Serves live HTML + /test.svg   │
                                                   └─────────────────────────────────┘
```

1. **Sender ([`ESP8266_-_Sender/ESP8266_-_Sender.ino`](ESP8266_-_Sender/ESP8266_-_Sender.ino))**:
   - Waits for the `"START_OK"` serial handshake at `9600` baud.
   - Acquires 100 samples per burst from analog input `A0` (~55 ms interval, toggling status LED pin `13`) and transmits them as a semicolon-delimited frame (`v0;v1;...;v99\n`).
2. **Receiver ([`ESP8266_-_Receiver/ESP8266_-_Receiver.ino`](ESP8266_-_Receiver/ESP8266_-_Receiver.ino))**:
   - Connects to Wi-Fi, registers `http://esp8266.local` via mDNS, and sends `"START_OK"` over UART to start acquisition.
   - Parses incoming 100-sample frames, logs individual values and the batch mean (`Media`) to Serial, and renders a live 1020×220 SVG polyline waveform at `/test.svg` embedded inside an auto-refreshing (5 s) HTML page at `/`.

### Live `/test.svg` Waveform Output (`drawGraph()`)

Sample 100-point analog step-response burst (`analogRead(A0) / 4`, ~55 ms sample interval over a ~5.5 s window) rendered using the exact `1020×220` SVG vector generator served by `drawGraph()` on the ESP8266:

![Sample ESP8266 Live SVG Waveform Output](docs/sample-waveform.svg)

---

## Setup & Usage

### 1. Hardware Wiring

- Connect **Sender `TX` → Receiver `RX`**, **Sender `RX` ← Receiver `TX`** (use a 5 V → 3.3 V level shifter if the sender MCU uses 5 V logic!), and share a common **`GND`**.
- Connect your analog voltage signal (0–3.3 V or 0–5 V depending on sender ADC range) to **`A0`** on the sender board.
- *(Note: Disconnect cross-wired UART lines while flashing via USB-UART if sharing `Serial` pins `GPIO1`/`GPIO3`.)*

### 2. Configure Wi-Fi & Flash

1. Open [`ESP8266_-_Receiver/ESP8266_-_Receiver.ino`](ESP8266_-_Receiver/ESP8266_-_Receiver.ino) and set your network credentials:
   ```cpp
   const char *ssid = "YOUR_WIFI_SSID";
   const char *password = "YOUR_WIFI_PASSWORD";
   ```
2. Flash `ESP8266_-_Receiver.ino` onto the ESP8266 board (requires the **ESP8266 Arduino Core**).
3. Flash `ESP8266_-_Sender.ino` onto the acquisition microcontroller.
4. Open a browser on the same network at `http://esp8266.local/` (or the IP address printed on the receiver's serial monitor at `9600` baud).

---

## License

Distributed under the [GNU General Public License v3.0](LICENSE) (with embedded web-server boilerplate adapted from Majenko Technologies' ESP8266 `AdvancedWebServer` example under BSD-3-Clause).
