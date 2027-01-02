---
title: "Building an Offline OBD-II Telemetry and Diagnostic Tool for the Honda CB350 Using an ESP32-C3"
description: "How an ESP32-C3 Super Mini and an 8 MHz MCP2515 CAN module became a 100% offline Honda CB350/GB350 OBD-II telemetry dashboard and diagnostic tool. Covers 29-bit extended CAN, mcp_can patches, ISO-TP multi-frame DTCs, NRC=0x78 handling, gzipped PROGMEM web UI, SSE, SoftAP fallback, and HTTP POST OTA."
publishDate: 2027-01-02
category: "Hardware"
tags:
  - "ESP32"
  - "ESP32-C3"
  - "OBD-II"
  - "CAN Bus"
  - "MCP2515"
  - "Honda CB350"
  - "ISO-TP"
  - "Embedded Systems"
  - "IoT"
  - "OTA"
  - "Hardware"
  - "DIY"
heroImage: ../../assets/blog/building-an-offline-obd-ii-telemetry-diagnostic-tool-for-the-honda-cb350-cover.png
heroAlt: "An ESP32-C3 Super Mini board with glowing cyan telemetry traces and faint gauge arcs next to a maroon Honda CB350 motorcycle."
featured: true
draft: false
---

> **TL;DR**
> - Built a 100% offline OBD-II telemetry cluster and diagnostic bridge for Honda CB350 / GB350 (BS6 / Euro 5) motorcycles on an ESP32-C3 Super Mini and an 8 MHz MCP2515 CAN module (`v2.2.0`).
> - Replaced a flaky bidirectional level shifter with a passive `10 kΩ / 20 kΩ` divider on `MISO`, patched `mcp_can.cpp` to drop SPI to `250 kHz` and preserve custom pins, and eliminated `Core 0` panics by removing `Serial.printf()` and guarding CAN buffer lengths (`len <= 8`).
> - Cracked a silent bus (`OK: 0`, `TX_ERR: 0`) by switching from 11-bit `0x7DF` to 29-bit extended CAN (`0x18DB33F1` / `0x18DAF110`) at `500 kbps` with MCP2515 hardware RX filters (`MCP_STDEXT`).
> - Polls 10 live Mode `01` PIDs (weighted to update `RPM`, `Speed`, and `TPS` at `2.5 Hz`, rotating 7 slower PIDs every `~2.8 s`), reads single- and multi-frame DTCs (`Mode 03`/`07`) over ISO-TP with sequence checking, and clears DTCs (`Mode 04`) while handling `NRC=0x78` and `NRC=0x22`.
> - Serves an animated, zero-dependency HTML5 + inline SVG dashboard gzipped into `PROGMEM` (`32,593 B` raw to `8,998 B` gzipped) over `http://cb350.local/` (or fallback SoftAP `CB350-OBD` at `192.168.4.1`) with Server-Sent Events (`GET /events`) and authenticated raw-binary HTTP POST OTA updates (`POST /api/ota`).
> - Full firmware, patched driver, schematic, sample capture, and docs: [`viruchith/esp32-obd2`](https://github.com/viruchith/esp32-obd2).

---

## Why Build an Offline Motorcycle Bridge

Most off-the-shelf Bluetooth OBD-II dongles struggle with motorcycle CAN quirks or lock live telemetry behind closed phone apps and accounts. I wanted a small, inexpensive bridge for my **Honda CB350 / GB350** (BS6 / Euro 5) that reads live engine data, reads and clears standard EFI fault codes, works offline, and serves a browser dashboard straight off the microcontroller over Wi-Fi and mDNS (`http://cb350.local/`).

The finished project in [`viruchith/esp32-obd2`](https://github.com/viruchith/esp32-obd2) (`v2.2.0`) runs on a ~$3 **ESP32-C3 Super Mini** paired with an **8 MHz MCP2515 + TJA1050 CAN module**, keeping both the full USB Serial command interface (`cb350_obd2_serial.ino` preserved alongside `cb350_obd2_web/cb350_obd2_web.ino`) and an animated offline instrument-cluster web UI.

> **Safety note:** Leave OBD-II `Pin 16 (+12V)` and `Pin 7 (K-Line)` unconnected. Keep your laptop unplugged from AC wall power whenever it is connected to the motorcycle over USB-C.

---

## System and Hardware Architecture

![Honda CB350 / GB350 ESP32-C3 CAN Bridge Circuit Diagram](../../assets/blog/cb350-obd2-circuit-diagram.svg)

*Source schematic: [`circuit-diagram.svg`](https://github.com/viruchith/esp32-obd2/blob/main/circuit-diagram.svg) in `esp32-obd2`.*

```mermaid
flowchart LR
    ECU["Honda CB350/GB350 ECU (0x18DAF110)"] <-->|"CAN_H (Pin 6) / CAN_L (Pin 14) 500 kbps 29-bit"| TJA["TJA1050 Transceiver (J1 120R OPEN)"]
    TJA <--> MCP["MCP2515 Controller (8 MHz XTAL)"]
    MCP -->|"SO/MISO via 10k/20k divider -> GPIO 5"| ESP["ESP32-C3 Super Mini (Single-Core RISC-V, 4MB Flash)"]
    ESP -->|"SCK GPIO 4 / MOSI GPIO 6 / CS GPIO 7 (SPI 250 kHz)"| MCP
    ESP -->|"GPIO 0 (220R) / GPIO 1 (220R)"| LEDS["Status LEDs (Red / Green, active-HIGH)"]
    ESP <-->|"USB CDC Serial (115200 baud)"| USB["Serial Monitor (p/d/e/c/r/s/l/h)"]
    ESP <-->|"Wi-Fi STA (DHCP) or SoftAP (CB350-OBD 192.168.4.1)"| NET["Local Wi-Fi / mDNS (cb350.local)"]
    NET <-->|"HTTP GET/POST + SSE /events (Port 80)"| WEB["Browser Dashboard (SVG + Vanilla JS)"]
    NET -->|"POST /api/ota (X-OTA-Key, raw .bin)"| OTA["OTA Client (curl / script)"]
```

| Component | Details |
| :--- | :--- |
| MCU | `ESP32-C3 Super Mini` (single-core RISC-V, `327,680 B` usable SRAM, `4 MB` Flash, no PSRAM) |
| CAN controller | `MCP2515 + TJA1050` module with `8.000 MHz` crystal (`MCP_8MHZ`), `J1` (`120 Ω`) termination jumper removed |
| Level shifting | Passive `10 kΩ / 20 kΩ` voltage divider on `MISO` (`SO`) only |
| Status LEDs | Red (`GPIO 0`) and Green (`GPIO 1`) via `220 Ω` resistors to `GND` (active-HIGH) |
| Bike interface | Honda 6-pin to 16-pin OBD-II adapter (`Pin 6` `CAN_H`, `Pin 14` `CAN_L`, `Pin 5` `SGND`) |

| ESP32-C3 Pin | Connected To | Notes |
| :--- | :--- | :--- |
| `GPIO 4` | MCP2515 `SCK` | Direct |
| `GPIO 5` | MCP2515 `SO` (`MISO`) | Via `10 kΩ / 20 kΩ` divider (5 V to ~3.33 V) |
| `GPIO 6` | MCP2515 `SI` (`MOSI`) | Direct |
| `GPIO 7` | MCP2515 `CS` | Direct |
| `GPIO 0` | Red LED anode | `220 Ω` to LED, cathode to `GND` |
| `GPIO 1` | Green LED anode | `220 Ω` to LED, cathode to `GND` |
| Unconnected | MCP2515 `INT` | Polled via `CAN0.checkReceive()` |

`GPIO 0` and `GPIO 1` avoid ESP32-C3 strapping pins (`2, 8, 9`) and USB CDC pins (`18, 19`). Both are reset with `gpio_reset_pin()` before `pinMode()` so no boot or RTC mux stays attached.

### Honda 16-Pin OBD-II Connector Pinout

![Honda 16-pin OBD-II connector pinout showing Signal Ground (Pin 5), CAN High (Pin 6), and CAN Low (Pin 14)](../../assets/blog/cb350-obd2-pinout.png)

*Honda OBD-II connector pinout (credit: FlexiHub). This build wires only `Pin 5` (Signal Ground), `Pin 6` (CAN High, ISO 15765-4), and `Pin 14` (CAN Low, ISO 15765-4 / SAE J2284), leaving `Pin 16` (Battery Power) and `Pin 7` (K Line) unconnected.*

---

## Phase 1: Fixing SPI Instability, `mcp_can.cpp`, and `Core 0` Panics

### Replacing the Bidirectional Level Shifter

Early breadboard builds put a 4-channel bidirectional logic level converter (`TIFEC0010`) between the 3.3 V ESP32-C3 and the 5 V MCP2515 board. Combined with long Dupont jumpers, it produced flaky SPI reads and repeated `MCP2515 init failed` errors.

Simplifying the wiring fixed it: `SCK` (`GPIO 4`), `MOSI` (`GPIO 6`), and `CS` (`GPIO 7`) connect directly from the 3.3 V ESP32-C3 to the MCP2515 inputs, while the single 5 V-to-3.3 V return line (`MCP2515 SO`) passes through a `10 kΩ` / `20 kΩ` resistor divider into `GPIO 5` (~3.33 V). Common `GND` ties the ESP32-C3, MCP2515, and OBD-II `Pin 5` together. Removing the `J1` (`120 Ω`) jumper keeps the module from double-terminating the motorcycle's CAN bus.

### Patching `mcp_can.cpp`

Stock `mcp_can` (`1.5.1`) still caused two problems on the ESP32-C3:

1. All seven `SPISettings(...)` calls defaulted to `10000000` (10 MHz), which is too fast over jumper wires and a passive resistor divider. Early bench tests lowered them to `1 MHz` to stabilize register reads (`CANSTAT: 0x80 | CANCTRL: 0x87`); the reference patch in [`patches/mcp_can.cpp`](https://github.com/viruchith/esp32-obd2/blob/main/patches/mcp_can.cpp) lowers all seven calls (lines 35, 51, 69, 87, 103, 121, and 138) to `250000` Hz (250 kHz) to match the rise time across the `10 kΩ / 20 kΩ` divider.
2. `MCP_CAN::begin()` called `mcpSPI->begin();` (line 841), wiping out the custom SPI pin mapping. Commenting that line out preserves `SPI.begin(4, 5, 6, 7);` from `setup()`. Sketches never call `SPI.setFrequency()`.

The file lives under `patches/` so Arduino IDE does not compile a duplicate alongside `~/Documents/Arduino/libraries/mcp_can/mcp_can.cpp`. Passing `MCP_8MHZ` matches the physical `8.000M` crystal on the board.

### Eliminating `Core 0` Load-Access Panics

After SPI initialized, calling `Serial.printf()` triggered intermittent `Guru Meditation Error: Core 0 panic'ed (Load access fault)` crashes. Enabling `USB CDC On Boot`, running Serial at `115200` baud, forbidding `Serial.printf()` in favor of `Serial.print()` and `Serial.println()`, and gating every `CAN0.readMsgBuf()` access with `len <= 8` ended those crashes.

---

## Phase 2: The Silent Bus and 29-Bit Extended CAN

When the bench-tested setup first plugged into the CB350, it showed `OK: 0` and `TX_ERR: 0`. In CAN networking, `TX_ERR: 0` means the bike's ECU is physically ACKing frames on the wire. Swapping `CAN_H`/`CAN_L` or dropping to `250 kbps` immediately incremented transmit errors, confirming both wiring polarity and `500 kbps` baud rate.

The ECU ignored `0x7DF` requests because BS6 / Euro 5 motorcycles like the Honda CB350/GB350 use **29-bit extended CAN identifiers** rather than standard 11-bit car IDs. Alternating between `0x7DF` (11-bit) and `0x18DB33F1` (29-bit, `ext = 1`) returned a reply:

```text
RX 29-bit 0x18DAF110 [8]: 04 41 0C 00 00 AA AA AA
```

`04` is the ISO-TP single-frame byte count, `41` is a Mode `01` reply, `0C` is Engine RPM, and `00 00` is `0 RPM` (ignition ON, engine off).

In `v2.2.0`, the MCP2515 hardware RX filters drop unrelated bus frames before the two receive buffers can overflow ([`cb350_obd2_web.ino`](https://github.com/viruchith/esp32-obd2/blob/main/cb350_obd2_web/cb350_obd2_web.ino#L501-L524)), and `isValidSingleFrame()` checks the ISO-TP Single-Frame PCI length before decoding:

```cpp
bool isValidSingleFrame(const byte *buf, byte len, byte minPciLen) {
  if (len < 2 || len > 8)
    return false;
  if ((buf[0] & 0xF0) != 0x00)
    return false;
  byte sfLen = buf[0] & 0x0F;
  return (sfLen >= minPciLen && sfLen <= 7 && len >= (byte)(sfLen + 1));
}

bool initCan() {
  if (CAN0.begin(MCP_STDEXT, CAN_SPEED, MCP_CRYSTAL) != CAN_OK) {
    return false;
  }
  for (byte m = 0; m < 2; m++) {
    CAN0.init_Mask(m, 1, 0x1FFFFF00UL);
  }
  for (byte f = 0; f < 6; f++) {
    CAN0.init_Filt(f, 1, 0x18DAF100UL);
  }
  CAN0.setMode(MCP_NORMAL);
  return true;
}
```

Unused request bytes are padded with `0x55`, and raw frame logging only displays frames matching the `0x18DAF1xx` hardware filter.

---

## Phase 3: Supported PIDs, Weighted 2.5 Hz Polling, and Live Capture

Two common automotive PIDs stayed stuck at `--`: `0x05` (coolant temperature) and `0x42` (control module voltage). Querying the ECU's supported PID bitmasks (`0x00`, `0x20`, and `0x40`) returned the exact Mode `01` surface:

- `[0x01..0x20]`: `0x01`, `0x02`, `0x03`, `0x04`, `0x06`, `0x0B`, `0x0C`, `0x0D`, `0x0E`, `0x0F`, `0x11`, `0x1C`, `0x20`
- `[0x21..0x40]`: `0x21`, `0x40`
- `[0x41..0x60]`: `0x41`, `0x5C`

Because the CB350 is air cooled, coolant temp (`0x05`) is absent and oil temperature sits on `0x5C`. Rather than polling all 10 PIDs evenly at 1 Hz each, `nextPollPid()` ([line 526](https://github.com/viruchith/esp32-obd2/blob/main/cb350_obd2_web/cb350_obd2_web.ino#L526-L535)) runs every `100 ms` through `[0x0C, 0x0D, 0x11, <slow>]`. `RPM`, `Speed`, and `TPS` update every `400 ms` (`2.5 Hz`), while the 7 slower PIDs rotate through the fourth slot (~`2.8 s` full slow cycle):

```cpp
uint8_t nextPollPid() {
  uint8_t pid;
  if (pollSlot < NUM_FAST_PIDS) {
    pid = FAST_PIDS[pollSlot];
  } else {
    pid = SLOW_PIDS[slowPidIndex];
    slowPidIndex = (slowPidIndex + 1) % NUM_SLOW_PIDS;
  }
  pollSlot = (pollSlot + 1) % (NUM_FAST_PIDS + 1);
  return pid;
}
```

| Tier | PID | Signal | Formula | Unit | Min `sfLen` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Fast (`2.5 Hz`) | `0x0C` | Engine RPM | `((A * 256) + B) / 4` | `rpm` | `4` (`A, B`) |
| Fast (`2.5 Hz`) | `0x0D` | Vehicle Speed | `A` | `km/h` | `3` (`A`) |
| Fast (`2.5 Hz`) | `0x11` | Throttle Position (`TPS`) | `(A * 100) / 255` | `%` | `3` (`A`) |
| Slow (`~0.36 Hz`) | `0x5C` | Engine Oil Temp (`EOT`) | `A - 40` | `°C` | `3` (`A`) |
| Slow (`~0.36 Hz`) | `0x0F` | Intake Air Temp (`IAT`) | `A - 40` | `°C` | `3` (`A`) |
| Slow (`~0.36 Hz`) | `0x04` | Calculated Engine Load (`LOAD`) | `(A * 100) / 255` | `%` | `3` (`A`) |
| Slow (`~0.36 Hz`) | `0x0B` | Manifold Absolute Pressure (`MAP`) | `A` | `kPa` | `3` (`A`) |
| Slow (`~0.36 Hz`) | `0x0E` | Ignition Timing Advance (`ADV`) | `(A / 2) - 64` | `° BTDC` | `3` (`A`) |
| Slow (`~0.36 Hz`) | `0x06` | Short-Term Fuel Trim (`STFT`) | `(A - 128) * (100 / 128)` | `%` | `3` (`A`) |
| Slow (`~0.36 Hz`) | `0x21` | Distance with MIL On | `(A << 8) | B` | `km` | `4` (`A, B`) |

On-demand PID scans (`GET /api/pids` or Serial `p`) also read `0x01` (MIL flag and DTC count), `0x03` (fuel loop status), and `0x41` (current drive-cycle monitor hex string).

### Real Honda CB350 Serial Capture

Below is an excerpt from [`cb350_obd2_web/sample.log`](https://github.com/viruchith/esp32-obd2/blob/main/cb350_obd2_web/sample.log) showing live idle telemetry rising to `OK:1447` with `TX_ERR:0`, then clearing automatically to `--` after 3 seconds once ignition turns off and transmit errors rise:

```text
RPM:1452 | SPD:0kph | EOT:48C | IAT:31C | TPS:10.2% | LOAD:23.5% | MAP:93kPa | ADV:6.0d | STFT:-4.7% | MIL:0km | OK:1435 TX_ERR:0
RPM:1488 | SPD:0kph | EOT:48C | IAT:31C | TPS:10.2% | LOAD:23.9% | MAP:66kPa | ADV:6.0d | STFT:-4.7% | MIL:0km | OK:1445 TX_ERR:0
RPM:1375 | SPD:0kph | EOT:48C | IAT:31C | TPS:10.2% | LOAD:23.9% | MAP:66kPa | ADV:6.0d | STFT:-4.7% | MIL:0km | OK:1447 TX_ERR:4
...
RPM:--   | SPD:--kph | EOT:--C | IAT:--C | TPS:--% | LOAD:--% | MAP:--kPa | ADV:--d | STFT:--% | MIL:--km | OK:1447 TX_ERR:34
```

![Live Arduino IDE Serial Monitor showing Honda CB350 telemetry](../../assets/blog/cb350-obd2-serial-monitor-live.png)

*Live USB Serial Monitor capture (`115200` baud) from `esp32-obd2`.*

---

## Phase 4: ISO-TP Multi-Frame DTCs, `NRC=0x78`, and the Spanner Icon

### Reading Mode `03` (Stored) and Mode `07` (Pending) Fault Codes

Querying stored DTCs (`01 03`) initially returned a single ISO-TP First Frame:

```text
RAW 29-bit 0x18DAF110 [8]: 10 08 43 03 02 01 03 35
```

`10 08` marks an 8-byte multi-frame payload, `43 03` reports 3 stored codes, `02 01` decodes to `P0201` (Injector Circuit / Open, Cylinder 1), and `03 35` decodes to `P0335` (Crankshaft Position Sensor "A" Circuit). The third DTC never arrived until the reader sent an ISO-TP Flow Control frame (`{0x30, 0x00, 0x00, 0x55, 0x55, 0x55, 0x55, 0x55}`) to the ECU's physical address `0x18DA10F1`.

In `v2.2.0`, `runQueryDtcs()` reassembles up to `64` payload bytes (max 28 DTCs) and enforces `nextSeq` (`1..15` wrapping to `0`) on consecutive frames so dropped or out-of-order frames abort as incomplete instead of shifting bytes into bogus fault codes:

```mermaid
sequenceDiagram
    participant ESP as ESP32-C3
    participant ECU as ECU (0x18DAF110)

    ESP->>ECU: 0x18DB33F1 [01 03 55 55 55 55 55 55] (or 07)
    alt Single Frame (0 to 2 DTCs)
        ECU-->>ESP: 0x18DAF110 [0N 43 <cnt> A1 B1 A2 B2 55]
        Note over ESP: Decode DTC pairs immediately
    else Multi-Frame (3+ DTCs)
        ECU-->>ESP: 0x18DAF110 [10 LL 43 <cnt> A1 B1 A2 B2] (First Frame)
        ESP->>ECU: 0x18DA10F1 [30 00 00 55 55 55 55 55] (Flow Control: CTS, BS=0, STmin=0)
        loop Consecutive Frames until copied >= totalLen
            ECU-->>ESP: 0x18DAF110 [2S <bytes...>]
            Note over ESP: Check (buf[0] & 0x0F) == nextSeq, abort on mismatch
            Note over ESP: nextSeq = (nextSeq + 1) & 0x0F
        end
        Note over ESP: Reassemble into payload[64], clear nrc=0, decode pairs
    end
```

Each non-zero `(A, B)` pair formats into a 5-character code: `A[7:6]` maps `00`/`01`/`10`/`11` to `P`/`C`/`B`/`U`, `A[5:4]` gives `0` to `3`, `A[3:0]` gives hex `0` to `F`, and `B` gives two uppercase hex digits (so `0x01, 0x22` becomes `P0122`). Zero padding pairs (`0x00, 0x00`) are skipped.

### Clearing DTCs (`Mode 04`) and Negative Response Codes

Clearing fault codes returned two standard UDS/OBD-II responses:

- `NRC=0x78` (`ResponsePending`) means the ECU accepted the request and is still erasing fault memory. Extending the deadline by `+5 s` per pending response (capped at `15 s` total) lets Mode `04` finish with `Mode 44 ACK`, clearing both Mode `03` and Mode `07` to `0` DTCs. The same `5 s` / `15 s` logic applies to `runQueryDtcs()`.
- `NRC=0x22` (`ConditionsNotCorrect`) happens if the engine is running during a clear. Mode `04` requires ignition ON and engine OFF.

```mermaid
flowchart TD
    START["Send 0x18DB33F1 [01 04 55 55 55 55 55 55]"] --> WAIT["Wait (deadline = +5s, hard cap = +15s)"]
    WAIT --> RX{"RX 0x18DAF1xx"}
    RX -->|"buf[1] == 0x44"| OK["Return ok=true (Mode 44 ACK)"]
    RX -->|"buf[1] == 0x7F, buf[2] == 0x04, buf[3] == 0x78"| PEND["sawPending=true, extend deadline = min(now+5s, hardCap)"]
    PEND --> WAIT
    RX -->|"buf[1] == 0x7F, buf[2] == 0x04, buf[3] == 0x22"| ERR22["Return ok=false (Engine must be OFF, Ignition ON)"]
    RX -->|"buf[1] == 0x7F, buf[2] == 0x04, other NRC"| ERRX["Return ok=false (ECU rejected, NRC=0xXX)"]
    WAIT -->|"deadline expired"| TO["Return ok=false (timeout or nrc_78_timeout)"]
```

Even after EFI fault codes hit zero, the spanner icon stays lit on the dash. On the Honda CB350, that wrench icon is a cluster-managed maintenance reminder independent of OBD-II fault memory; reset it manually on the instrument cluster (`SET` button + ignition ON).

---

## Phase 5: The 100% Offline Web Dashboard (HTTP + SSE + SoftAP)

Once the serial engine stabilized, I built [`cb350_obd2_web/cb350_obd2_web.ino`](https://github.com/viruchith/esp32-obd2/blob/main/cb350_obd2_web/cb350_obd2_web.ino) (`2,425` lines) and [`dashboard.html`](https://github.com/viruchith/esp32-obd2/blob/main/dashboard.html) (`1,028` lines) so any phone or laptop can view gauges without internet access or external CDNs.

![Live Honda CB350/GB350 Offline OBD-II Web Dashboard](../../assets/blog/cb350-obd2-dashboard-live.png)

*Live browser dashboard served directly from ESP32-C3 `PROGMEM` over `http://cb350.local/`.*

### Gzipped `PROGMEM` UI and the SVG Needle Fix

Python compresses `dashboard.html` with `gzip.compress(src, compresslevel=9, mtime=0)` into `DASHBOARD_HTML_GZ[] PROGMEM` inside `cb350_obd2_web/dashboard_html.h`: `32,593 B` raw HTML, CSS, inline SVG, and vanilla JS shrinks to `8,998 B` gzipped (`27.6%`). Because there is no SPIFFS or LittleFS asset folder, the firmware streams it in `1024 B` chunks via `memcpy_P` with `Content-Encoding: gzip`, leaving the entire flash free for dual OTA slots.

A CSS conflict skewed the radial gauges (`RPM` 0 to 10,000 with an 8,500+ redline arc, `Speed` 0 to 160 km/h): CSS `.needle { transform-box: view-box; transform-origin: 150px 150px; }` compounded with the SVG attribute `transform="rotate(angle 150 150)"` and pushed the needle off-center on mobile WebKit/Safari. Removing the CSS `transform-origin`, setting initial `rotate(-120 150 150)` attributes in markup, and keeping `.gauge-svg { overflow: hidden; }` fixed alignment across browsers. Clearing DTCs uses a native `<dialog id="clearDialog" closedby="any">` modal with `autofocus` on Cancel and a pointer-bounds fallback when `closedBy` is unsupported.

### Single-Port `WiFiServer`, SSE, and SoftAP Fallback

Rather than pulling in `ESPAsyncWebServer` or `AsyncTCP` (which often break on newer Arduino-ESP32 releases), the firmware runs a single-port `WiFiServer` on port 80 using `httpServer.accept()` on Arduino core `>= 3` (`esp32:esp32 4.0.0`):

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as ESP32-C3 (Port 80)
    participant C as MCP2515 / ECU

    B->>S: GET /
    S-->>B: 200 OK (Content-Encoding: gzip, 8,998 B from PROGMEM)
    B->>S: GET /api/status
    S-->>B: 200 OK (initial JSON snapshot)
    B->>S: GET /events (Accept: text/event-stream)
    S-->>B: 200 OK (retry: 1500) + immediate telemetry frame
    loop Every 100 ms (when livePolling)
        S->>C: TX 0x18DB33F1 [02 01 <PID> 55 55 55 55 55]
        C-->>S: RX 0x18DAF110 [<len> 41 <PID> A B ...]
    end
    loop Every 250 ms
        S-->>B: data: {"rpm":1350,"spd":0,...}
    end
    B->>S: POST /api/polling?state=toggle
    S-->>B: 200 OK {"ok":true,"polling":false}
    S-->>B: data: {...,"polling":false}
```

Port 80 behavior in `v2.2.0`:

- `MAX_SSE_CLIENTS = 3`, formatted into static `sseBuf[1088]` for a single `c.write()` with `setNoDelay(true)` and `setTimeout(100)`. When all slots are full, eviction rotates round-robin (`nextEvictSlot`) instead of always dropping slot `0`.
- `pendingHttp[6]` accepts speculative browser preconnect sockets per loop pass and dispatches as soon as `\r\n\r\n` arrives (`1500 ms` idle timeout, evicting the oldest 0-byte slot when full) so Chrome preconnects cannot stall `GET /` or CAN polling.
- Log messages (`RAW ...`, `[INFO]`, `[OK]`, `[ERR]`) flow from a bounded `logQueue[16][96]` ring buffer as `event: log` frames (capped at `150` lines in the DOM). If no SSE message arrives for `> 2000 ms`, the UI dims and marks `DISCONNECTED / STALE`.
- STA mode joins your configured SSID via DHCP and announces `http://cb350.local/` via mDNS (`WiFi.setSleep(false)` disables modem sleep to cut mobile-hotspot latency). If STA fails within `10 s` (or `WIFI_SSID` is left as a placeholder), the ESP32 falls back to SoftAP `CB350-OBD` at `192.168.4.1`.
- While in SoftAP fallback, `maybeRetryStaFromAp()` runs an async `WiFi.scanNetworks(true)` every `30 s` only when no AP, SSE, or HTTP clients are attached, switching back to STA and calling `restartHttpServer()` and restarting mDNS once the hotspot returns.

### REST API and USB Serial Commands

| Method & Route | Purpose | Notes |
| :--- | :--- | :--- |
| `GET /` | Offline HTML dashboard | Gzipped `PROGMEM` |
| `GET /events` | SSE telemetry (`250 ms`) and `event: log` | `503` during OTA |
| `GET /api/status` | Live snapshot JSON | Includes `canReady`, `busy`, `ota`, `ledR`, `ledG`, `sketchBytes`, `otaMaxBytes` |
| `POST /api/polling?state=toggle\|pause\|resume` | Pause or resume CAN polling | `503` during OTA |
| `POST /api/raw?state=toggle\|on\|off` | Toggle raw CAN logging | Serial and web console |
| `GET /api/pids` | Supported PID masks and `0x01`/`0x03`/`0x41` | `409` busy, `503` OTA |
| `GET /api/dtcs?mode=03\|07` | Read stored or pending DTCs | ISO-TP single/multi-frame |
| `POST /api/dtcs/clear` | Clear DTCs (`Mode 04`) | `NRC=0x78` wait, `NRC=0x22` message |
| `POST /api/ota` | Authenticated raw `.bin` upload | `X-OTA-Key`, optional `X-OTA-MD5` |

All USB Serial commands (`115200` baud) stay active alongside the web UI: `p` (PID scan), `d` (Mode `03`), `e` (Mode `07`), `c` (Mode `04`), `r` (raw toggle), `s` (pause/resume), `l` (LED self-test), and `h`/`?` (help and active IP).

---

## Phase 6: Cooperative Concurrency and Status LEDs

All user code runs cooperatively inside `loop()` on the single-core ESP32-C3 with no secondary FreeRTOS tasks or CAN ISRs. The hazards are reentrancy, overlapping CAN/flash access, leaked pause flags on early returns, and socket stalls:

```mermaid
stateDiagram-v2
    [*] --> BOOT
    BOOT --> NORMAL : "Wi-Fi/AP + mDNS + HTTP ready, initial initCan() attempted"
    NORMAL --> DIAG : "canReady && ScopedDiagGuard acquired (p/d/e/c or /api/pids, /api/dtcs, /api/dtcs/clear)"
    DIAG --> NORMAL : "Guard destructor restores livePolling, resets lastPollMs, clears diagBusy"
    NORMAL --> OTA : "POST /api/ota authenticated & Content-Length valid"
    OTA --> NORMAL : "Error/Timeout -> Update.abort(), restore livePolling"
    OTA --> PENDING_REBOOT : "Update.end(true) OK -> 200 OK sent"
    PENDING_REBOOT --> [*] : "800 ms elapsed -> Serial.flush() + ESP.restart()"
```

A small RAII guard ([`cb350_obd2_web.ino#L207-L225`](https://github.com/viruchith/esp32-obd2/blob/main/cb350_obd2_web/cb350_obd2_web.ino#L207-L225)) prevents overlapping diagnostics from Serial and HTTP (or two browser tabs) and guarantees `livePolling` is restored on every exit path:

```cpp
struct ScopedDiagGuard {
  bool acquired;
  bool savedPolling;
  ScopedDiagGuard() : acquired(false), savedPolling(false) {
    if (!diagBusy && !otaInProgress) {
      acquired = true;
      diagBusy = true;
      savedPolling = livePolling;
      livePolling = false;
    }
  }
  ~ScopedDiagGuard() {
    if (acquired) {
      livePolling = savedPolling;
      lastPollMs = millis();
      diagBusy = false;
    }
  }
};
```

Four other guards handle edge cases during long sessions:

- `startNetwork()` runs before `initCan()` so the dashboard and OTA stay reachable even if the MCP2515 is unplugged; `loop()` retries CAN init every `2000 ms` and diagnostic routes return `503 can_not_ready` until ready.
- `bufAppendf()` replaces raw `pos += snprintf(...)` arithmetic to avoid `size_t` underflow on truncation across static buffers (`jsonBuf[1024]`, `sseBuf[1088]`, `escBuf[220]`, `otaBuf[1024]`).
- All timers use rollover-safe unsigned subtraction or signed difference (`(long)(deadline - millis()) > 0`), and `cachedSketchBytes` / `cachedOtaMaxBytes` are read once in `setup()` instead of every `250 ms` SSE push.
- `noteValidEcuRx()` stamps `lastRxMs` on every valid reply; after `> 3000 ms` of silence while polling, `data = Telemetry()` clears stale readings while preserving `rxOk` and `txErr`.

### Status LED Patterns (`v2.2.0`)

| State | Red (`GPIO 0`) | Green (`GPIO 1`) |
| :--- | :--- | :--- |
| Boot / waiting for bike (`!canReady \|\| lastRxMs == 0`) | Blink `500 ms` ON / `500 ms` OFF | OFF |
| Connected and receiving live ECU frames | OFF | `60 ms` pulse per valid frame (~10 Hz) |
| Connected and polling paused | OFF | Blink `500 ms` ON / `500 ms` OFF |
| HTTP OTA upload or pending reboot | Alternates with Green (`100 ms`) | Alternates with Red (`100 ms`) |

---

## Phase 7: Authenticated Raw-Binary HTTP POST OTA (`POST /api/ota`)

Flashing once over USB with **`No FS 4MB (2MB APP x2)`** (`PartitionScheme=no_fs`) removes the wasted filesystem partition and leaves two equal `2,031,616 B` OTA app slots. Under `esp32:esp32 4.0.0`, the `v2.2.0` build uses `1,124,653 B` (`55%`) of one slot (~907 KB free) and `50,916 B` (`15%`) of global RAM (`276,764 B` free).

```mermaid
sequenceDiagram
    participant C as curl / OTA Client
    participant H as handleHttpClient + handleOtaUpload
    participant U as ESP32 Update (inactive app slot)

    C->>H: POST /api/ota + Headers (X-OTA-Key, Content-Length, optional X-OTA-MD5, Expect: 100-continue)
    Note over H: Header parser stops byte-exactly at CRLFCRLF
    alt OTA_SECRET_KEY empty or placeholder
        H-->>C: 403 Forbidden (ota_disabled)
    else X-OTA-Key missing or fails secureEquals()
        H-->>C: 401 Unauthorized
    else diagBusy or otaInProgress
        H-->>C: 409 Conflict
    else chunked / multipart / invalid Content-Length
        H-->>C: 400 / 415 Error
    else Valid
        H->>H: otaInProgress=true, pause CAN, closeAllSseClients()
        H->>U: Update.begin(contentLength, U_FLASH) [+ setMD5()]
        opt Expect: 100-continue
            H-->>C: HTTP/1.1 100 Continue
        end
        loop Fixed 1024-byte otaBuf (10s stall / 120s total timeout)
            C->>H: Raw .bin bytes
            Note over H: Verify byte[0] == 0xE9
            H->>U: Update.write(otaBuf, got) + yield()
        end
        alt Stream/Write/MD5 Error
            H->>U: Update.abort()
            H->>H: Restore livePolling, otaInProgress=false
            H-->>C: 400 / 500 JSON Error
        else Success
            H->>U: Update.end(true)
            H-->>C: 200 OK {"ok":true,"status":"updated","rebootInMs":800}
            Note over H: loop() waits 800 ms -> Serial.flush() -> ESP.restart()
        end
    end
```

Before touching flash, `handleOtaUpload()` runs these checks:

- Fails closed with `403` if `OTA_SECRET_KEY` is empty or left at `"CHANGE_ME_CB350_OTA_SECRET"`.
- Checks `X-OTA-Key` with constant-time XOR accumulation (`secureEquals()`, [lines 1381-1391](https://github.com/viruchith/esp32-obd2/blob/main/cb350_obd2_web/cb350_obd2_web.ino#L1381-L1391)).
- Parses headers one byte at a time until `\r\n\r\n` (`endMatch == 4`) so payload byte `0` is never over-read, rejects chunked transfers (`400`) and `multipart/form-data` (`415`), closes SSE clients before `Update.begin()`, verifies ESP32 app magic byte `0xE9`, supports `Expect: 100-continue` and optional `X-OTA-MD5`, and calls `Update.abort()` on any error so the active slot stays intact.

```bash
# Compile binary for OTA (no_fs partition table)
arduino-cli compile \
  --fqbn esp32:esp32:esp32c3:CDCOnBoot=cdc,PartitionScheme=no_fs \
  --output-dir build \
  cb350_obd2_web

# Upload raw app binary (never .merged.bin, never -F multipart)
curl -X POST http://cb350.local/api/ota \
  -H "X-OTA-Key: YOUR_SECRET_KEY" \
  -H "X-OTA-MD5: $(md5 -q build/cb350_obd2_web.ino.bin)" \
  --data-binary "@build/cb350_obd2_web.ino.bin"
```

On success the ESP32 replies `{"ok":true,"status":"updated","bytes":...,"rebootInMs":800}` and reboots into the new slot after `800 ms`. On Linux, replace `md5 -q` with `md5sum "$BIN" | awk '{print $1}'`.

---

## Moving Off the Breadboard

For permanent use on the bike, move the circuit onto a `5 × 7 cm` double-sided perfboard using female pin headers so both the ESP32-C3 Super Mini and MCP2515 stay removable. Keep the `10 kΩ / 20 kΩ` divider leads short between `MCP2515 SO` and `GPIO 5`, and zip-tie the OBD-II harness for vibration strain relief.

---

## FAQ

**Why did `OK: 0` with `TX_ERR: 0` mean the wiring was already working?**
In CAN, zero transmit errors means another node acknowledged the frame at the electrical layer. Here, the ECU ACKed at `500 kbps` but ignored `0x7DF` (11-bit) requests until the probe switched to 29-bit extended ID `0x18DB33F1`.

**Why lower `mcp_can.cpp` SPI speed to `250 kHz`?**
Passive resistor dividers (`10 kΩ / 20 kΩ`) and jumper capacitance round off sharp edges at the stock `10 MHz` SPI clock. Dropping all seven `SPISettings` calls in `patches/mcp_can.cpp` to `250000` Hz keeps reads clean without an active level shifter.

**Does `Mode 04` reset the Honda CB350 service spanner icon?**
No. `Mode 04` clears EFI fault codes and turns off the MIL only. The scheduled maintenance spanner icon is controlled separately by the instrument cluster (`SET` button + ignition ON).

**Why use `No FS 4MB (2MB APP x2)` instead of a default ESP32 partition scheme?**
Because `dashboard.html` is gzipped directly into `PROGMEM` (`8,998 B`), no SPIFFS/LittleFS partition is needed. `no_fs` maximizes both OTA app slots to `2,031,616 B` each.

---

## Source Repository and References

- Repository: [`https://github.com/viruchith/esp32-obd2`](https://github.com/viruchith/esp32-obd2)
  - Web + SSE + OTA firmware (`v2.2.0`): [`cb350_obd2_web/cb350_obd2_web.ino`](https://github.com/viruchith/esp32-obd2/blob/main/cb350_obd2_web/cb350_obd2_web.ino)
  - Serial-only baseline: [`cb350_obd2_serial.ino`](https://github.com/viruchith/esp32-obd2/blob/main/cb350_obd2_serial.ino)
  - Patched MCP2515 driver: [`patches/mcp_can.cpp`](https://github.com/viruchith/esp32-obd2/blob/main/patches/mcp_can.cpp)
  - Uncompressed dashboard source & real capture log: [`dashboard.html`](https://github.com/viruchith/esp32-obd2/blob/main/dashboard.html) and [`cb350_obd2_web/sample.log`](https://github.com/viruchith/esp32-obd2/blob/main/cb350_obd2_web/sample.log)
  - Wiring schematic: [`circuit-diagram.svg`](https://github.com/viruchith/esp32-obd2/blob/main/circuit-diagram.svg)
  - Full architecture & changelog: [`TECHNICAL.md`](https://github.com/viruchith/esp32-obd2/blob/main/TECHNICAL.md) and [`CHANGELOG.md`](https://github.com/viruchith/esp32-obd2/blob/main/CHANGELOG.md)
