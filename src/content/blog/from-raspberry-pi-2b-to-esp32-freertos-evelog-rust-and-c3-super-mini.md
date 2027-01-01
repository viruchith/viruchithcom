---
title: "From Raspberry Pi 2B to Dual-Core ESP32, Rust EveLog, and a Single-Core C3 Super Mini: A Homelab Engineering Log"
description: "How a Raspberry Pi 2 Model B running DietPi evolved into a dual-core ESP32-WROOM-32 (v1.4.1), a lightweight Rust event ingestion daemon (EveLog), and a soldered single-core ESP32-C3 Super Mini (v1.3.4). Covers BMP280 barometric monitoring, RMT RX DHT22 capture, FreeRTOS mutexes, raw-binary OTA updates, and 3D-printed enclosures."
publishDate: 2026-12-26
updatedDate: 2027-01-01
category: "Hardware"
tags:
  - "Homelab"
  - "Raspberry Pi"
  - "DietPi"
  - "ESP32"
  - "ESP32-C3"
  - "BMP280"
  - "FreeRTOS"
  - "Rust"
  - "Embedded Systems"
  - "OTA"
  - "IoT"
  - "Concurrency"
  - "Self-Hosting"
  - "Hardware"
heroImage: ../../assets/blog/from-raspberry-pi-2b-to-esp32-freertos-evelog-rust-and-c3-super-mini-cover.png
heroAlt: "Isometric hardware architecture diagram connecting a Raspberry Pi 2B DietPi edge server, a 38-pin ESP32-WROOM-32 door and network monitor, and a compact ESP32-C3 Super Mini bedroom monitor with an OLED display."
featured: true
draft: false
---

> **TL;DR**
> - Repurposed a Raspberry Pi 2 Model B with DietPi, MiniDLNA, Transmission, miniserve, MicroBin, AriaNg, and DietPi-Dashboard, all running under 100 MB of the Pi's 1 GB RAM.
> - First wired a DHT22 sensor, 7-segment display, active buzzer, and magnetic reed switch to the Pi's GPIO with a Python script for ISP outage alerts and door alarms.
> - Moved real-time I/O to a dual-core ESP32-WROOM-32 (38-pin, now `v1.4.1`) running FreeRTOS in C++: Core 0 handles Wi-Fi, HTTP/OTA, and the watchdog; Core 1 handles the door switch, buzzer, DHT22, BMP280 barometer, and TM1637 display (moved from `GPIO 21/22` to `GPIO 27/26`), backed by dual priority queues (`16`/`64`), `g_prefs_mux`, and raw-binary `POST /update` OTA.
> - Built [EveLog](https://github.com/viruchith/EveLog) (`v0.4.0`) in Rust (Axum and Tokio) for ARMv7 DietPi. It writes RAMlog-safe daily JSONL logs, mirrors `telemetry.dht22` and `telemetry.bmp280` into separate CSV files via `[csv_mirrors]`, and optionally fans out to SSE, HMAC-SHA256 webhooks, and MQTT.
> - Added a bedroom monitor on a single-core ESP32-C3 Super Mini (now `v1.3.4`). After learning to solder and shorting Board #1 with exposed wires, I fixed brownouts on Board #2, Y-spliced a BMP280 (`0x76`) in parallel with the SSD1306 OLED (`0x3C`) on `GPIO 3/4` under `g_i2c_mux`, switched DHT22 reads to ESP-IDF RMT RX without masking interrupts, and added a 5 s pressure page, non-blocking USB CDC logging, and raw-binary OTA.
> - Added 3D-printable STL enclosures in `3dprints/` for the ESP32-C3 Super Mini, ESP32-WROOM-32, and Raspberry Pi 2 Model B.
> - Code, schematics, and STLs live in [`viruchith/HomeIOTScripts`](https://github.com/viruchith/HomeIOTScripts) and [`viruchith/EveLog`](https://github.com/viruchith/EveLog).

---

## How a Spare Pi Turned Into a Multi-Node Homelab

I pulled an old **Raspberry Pi 2 Model B** out of a drawer, flashed **DietPi**, and used it for UPnP movie streaming and overnight downloads. An unreliable local ISP pushed it into monitoring duty: a Python script on GPIO with a DHT22 sensor, a 7-segment display, a buzzer for outage alerts, and a magnetic reed switch on the door. That led to a dual-core **ESP32-WROOM-32** running C++ and FreeRTOS, a **Rust** logging daemon so the ESP32 did not wear out flash, and a soldered **ESP32-C3 Super Mini** for the bedroom.

Once both ESP32 boards stayed stable, I added **BMP280 barometric pressure** sensors to each node to cross-check DHT22 temperatures, moved DHT22 reads on the C3 to hardware **RMT RX** capture, put HTTP and **raw-binary OTA updates** into dedicated `esp_http_server` tasks, split telemetry into `telemetry.dht22` and `telemetry.bmp280`, and collected **3D-printable enclosures** to get the wiring off open breadboards.

```mermaid
flowchart LR
    P1["Phase 1: Pi 2B Utility Box (<100 MB RAM)<br/>DietPi + MiniDLNA + Transmission<br/>miniserve + MicroBin + AriaNg + Dashboard"] --> P2["Phase 2: Pi 2B GPIO Monolith<br/>Python + DHT22 + 7-Seg + Buzzer + Reed"]
    P2 --> P3["Phase 3: Dual-Core ESP32-WROOM-32<br/>FreeRTOS C++ | Core 0 + Core 1<br/>esp32-hall-01"]
    P3 --> P4["Phase 4: Rust EveLog Daemon<br/>ARMv7 Axum + Tokio on DietPi<br/>JSONL / csv_mirrors / SSE / Webhooks / MQTT"]
    P4 --> P5["Phase 5: Single-Core ESP32-C3 Super Mini<br/>Soldered + OLED + RGB + DHT22<br/>esp32-c3-bed-01"]
    P5 --> P6["Phase 6: Barometric, RMT, OTA & Cases<br/>BMP280 on Both Nodes | WROOM v1.4.1 & C3 v1.3.4<br/>esp_http_server OTA + 3dprints/ STLs"]
    P3 -->|"HTTP POST /events<br/>(Bearer Auth)"| P4
    P5 -->|"HTTP POST /events<br/>(Bearer Auth)"| P4
```

---

## Phase 1: Raspberry Pi 2 Model B With DietPi, MiniDLNA, and Transmission

The **Raspberry Pi 2 Model B** has modest specs (quad-core ARMv7 Cortex-A7, 1 GB RAM, 100 Mbps Ethernet, microSD boot), so **DietPi** suits it well. DietPi strips out desktop bloat, includes `dietpi-software` for quick installs, and defaults `/var/log` and `/tmp` to **RAMlog** (`tmpfs`) to spare the microSD card from constant writes.

That RAMlog setup is helpful for a lightweight utility box, though it creates a silent data-loss trap once you try to persist IoT event logs across reboots or power cuts. Phase 4 deals with that directly.

My initial Pi 2B stack stayed light enough that every service combined runs under 100 MB of the board's 1 GB RAM:

| Service | Protocol / Role | Why It Fit the Pi 2B |
| --- | --- | --- |
| **MiniDLNA** (`minidlna`) | UPnP / DLNA media server | No transcoding; streams movies directly over LAN to TVs, phones, and laptops with low RAM usage. |
| **Transmission** (`transmission-daemon`) | Headless BitTorrent client | Lightweight C daemon with a web UI, running continuously at about 2 to 3 W. |
| **miniserve** (`miniserve`) | Rust HTTP file server | Serves and uploads files over LAN with a single small binary and minimal RAM usage. |
| **MicroBin** (`microbin`) | Self-hosted pasteboard and quick sharing | Single lightweight binary for snippets and notes on the LAN without needing a database server. |
| **AriaNg** | Web UI for aria2 downloads | Static frontend served with tiny overhead for managing HTTP/magnet downloads. |
| **DietPi-Dashboard** | Web system monitor | Native lightweight dashboard for checking CPU, RAM, disk, and service status. |
| **DietPi-RAMlog** | `tmpfs` system logging | Cuts flash write amplification on the microSD card. |

Everything ran fine until the local ISP started stalling for 10 seconds or dropping out for 20 minutes at a time. Transmission queues fell to 0 KB/s, SSH froze, and unless I was looking at a terminal, I had no record of when the line went down or came back.

---

## Phase 2: The First Monitor in Python on Pi GPIO

With the Pi 2B already running 24/7 and its 40-pin header unused, I wired up four components directly to GPIO: a **DHT22 (AM2302)** temperature and humidity sensor, a **4-digit 7-segment display** (TM1637-style serial bus) for status and readings, an **active buzzer** for outage and rebound alerts, and a **magnetic reed door sensor** with a pull-up resistor to handle arm/disarm entry alarms.

A Python script on the Pi polled the internet connection, read the DHT22, updated the 7-segment display, watched the door switch, and pulsed the buzzer. It worked, though running real-time hardware loops in user-space Python on Linux quickly ran into practical limits:

- A DHT22 relies on microsecond pulse widths (~26 to 28 µs for `0`, ~70 µs for `1`). Linux scheduling and Python garbage collection pauses occasionally broke bit-banged reads and caused sporadic `NaN` or checksum errors.
- Driving the display's clock and data lines alongside sleep-based buzzer pulses and blocking network probes required messy threading or async glue.
- Tying the alarm to the Pi meant keeping the sensor physically near the router and storage, and rebooting the Pi for updates took down door and outage monitoring.
- Using a full Linux SBC just to spin a tight GPIO polling loop felt wasteful when a ₹350 to ₹500 microcontroller is built for deterministic I/O.

So I moved the monitoring setup onto an **ESP32-WROOM-32**.

---

## Phase 3: Moving Everything to a Dual-Core ESP32-WROOM-32 (`v1.4.1`)

Wiring a **38-pin ESP32-WROOM-32 DevKit** onto a breadboard changed the whole project. I got a dual-core 32-bit Xtensa LX6 MCU, built-in 2.4 GHz Wi-Fi, hardware timers, NVS (Non-Volatile Storage) flash, and **FreeRTOS** built into the ESP-IDF and Arduino-ESP32 runtime, all drawing a fraction of a watt.

I migrated every sensor, display, alarm, and network check off the Pi onto the ESP32-WROOM-32 (`esp32-hall-01`). By `v1.4.1` (`2,473` lines of C++), the board also carried a **BMP280 barometric sensor** on hardware I2C, dedicated TM1637 pins, dual event queues with poison-message protection, and **authenticated raw-binary OTA updates**. The firmware lives in [`ESP32WROOMInternetTemperatureDoorMonitor.ino`](https://github.com/viruchith/HomeIOTScripts/blob/main/ESP32Scripts/ESP32WROOMInternetTemperatureDoorMonitor.ino), alongside its [maintenance guide](https://github.com/viruchith/HomeIOTScripts/blob/main/ESP32Scripts/esp32-wroom-temperature-door-monitor-maintenance-guide.md) and [hardware reference guide](https://github.com/viruchith/HomeIOTScripts/blob/main/ESP32%20and%20Raspberry%20Pi%20Home%20Sensors%20and%20Modules%20Reference%20Guide.md).

### Hardware Pin Mapping and Wiring Diagram (`v1.4.1`)

Adding the BMP280 in `v1.4.x` meant freeing the ESP32's default hardware I2C pins (`GPIO 21` and `GPIO 22`) by moving the bit-banged TM1637 display onto `GPIO 27` and `GPIO 26`:

| Component | Component Pin | ESP32-WROOM-32 GPIO | Engineering Notes |
| --- | --- | --- | --- |
| **BMP280 Barometric Sensor** (6-pin, `0x76`) | `SDA` / `SCL` | **GPIO 21** / **GPIO 22** | Dedicated I2C bus (`400 kHz`, `50 ms` timeout) |
| | `CSB` / `SDO` | **3V3** / **GND** | `CSB` locks I2C mode (do not wire to `5V`); `SDO` selects `0x76` |
| **TM1637 4-Digit Display** | `CLK` / `DIO` | **GPIO 27** / **GPIO 26** | Bit-banged driver moved off `21/22` in `v1.4.x`, with mutex and dirty-check |
| **3.3V Active Buzzer** (2-pin) | `+` / `-` | **GPIO 25** / **GND** | Digital HIGH/LOW via shared priority arbitrator |
| **DHT22 Sensor** | `DATA` | **GPIO 4** | 4.7 kΩ to 10 kΩ pull-up to `3V3` if using bare 4-pin module |
| **Magnetic Door Sensor** | Wire 1 / Wire 2 | **GPIO 32** / **GND** | `INPUT_PULLUP` (`LOW` = `CLOSED`, `HIGH` = `OPEN`) |
| **Power Rail** | `VCC` / `GND` | `3V3` / `GND` | Dedicated **5V / 1A to 2A** wall adapter (avoid flash pins `GPIO 6` to `11`) |

![ESP32-WROOM-32 38-Pin Door, Temperature, Barometric, and Internet Monitor Circuit Diagram](../../assets/blog/esp32-wroom-temperature-door-monitor-circuit.svg)

*Source schematic (REV 2.0 / `v1.4.1`): [`esp32-wroom-temperature-door-monitor-circuit.svg`](https://github.com/viruchith/HomeIOTScripts/blob/main/ESP32Scripts/esp32-wroom-temperature-door-monitor-circuit.svg) in `HomeIOTScripts`.*

### Dual-Core FreeRTOS Task Architecture

Espressif's Wi-Fi and lwIP TCP/IP stack run primarily on **Core 0**, leaving **Core 1** free for physical I/O. In `createTasks()` ([lines 2360-2375](https://github.com/viruchith/HomeIOTScripts/blob/main/ESP32Scripts/ESP32WROOMInternetTemperatureDoorMonitor.ino#L2360-L2375)), eight tasks are split across both cores while Arduino's `loop()` stays parked with `vTaskDelay(pdMS_TO_TICKS(1000))`:

```mermaid
flowchart TD
    subgraph Core1["Core 1 — Real-Time Hardware I/O"]
        Door["doorTask (Prio 3 | 4096 B)<br/>50ms debounce | reed switch"]
        Buz["buzzerTask (Prio 3 | 4096 B)<br/>Priority arbitrator | 180s cap"]
        Sens["sensorTask (Prio 1 | 6144 B)<br/>DHT22 + BMP280 @ 2.5s | 5-sample median"]
        Disp["displayTask (Prio 1 | 4096 B)<br/>TM1637 27/26 | clock / temp / otA"]
    end

    subgraph Sync["Synchronization & Persistence"]
        StateMux["g_state_mux (Mutex)<br/>SystemState g_state"]
        PrefsMux["g_prefs_mux (Mutex)<br/>g_prefs_mux -> g_state_mux"]
        DispMux["TM1637Driver::_mux (Mutex)<br/>Dirty-checked CLK/DIO"]
        LogMux["g_log_mux (Mutex)<br/>Bounded 200ms Serial logs"]
        AlertQ["g_alert_queue (16 x 320 B)<br/>High priority alerts"]
        TelemQ["g_telem_queue (64 x 320 B)<br/>dht22 + bmp280 telemetry"]
        ChirpQ["g_chirp_queue (8 items)<br/>Decoupled buzzer chirps"]
        OTAFlag["g_ota_in_progress<br/>std::atomic bool"]
        NVS["NVS Flash (Preferences)<br/>Persists armed flag"]
    end

    subgraph Core0["Core 0 — Networking, HTTP/OTA & Control"]
        NetWdt["netWatchdogTask (Prio 2 | 8192 B)<br/>TCP:443/53 probes + Wi-Fi backoff"]
        Httpd["httpd (esp_http_server)<br/>Prio 2 | 8192 B | API + POST /update"]
        Telem["telemetryTask (Prio 1 | 8192 B)<br/>Dual-queue HTTP + poison guard"]
        Ctrl["controlTask (Prio 1 | 6144 B)<br/>Serial CLI (115200) + deferred reboot"]
    end

    Door --> StateMux
    Door --> ChirpQ
    Door --> AlertQ
    ChirpQ --> Buz
    StateMux --> Buz
    Sens --> StateMux
    Sens --> AlertQ
    Sens --> TelemQ
    StateMux --> Disp
    Disp --> DispMux
    NetWdt --> StateMux
    NetWdt --> AlertQ
    Httpd --> OTAFlag
    Httpd --> PrefsMux
    Httpd --> AlertQ
    AlertQ -->|"1. Peek/Pop First"| Telem
    TelemQ -->|"2. Peek/Pop When Alert Q Empty"| Telem
    Ctrl --> PrefsMux
    Ctrl --> AlertQ
    PrefsMux --> NVS
    Telem -->|"POST /events<br/>(Bearer Token)"| Pi["Raspberry Pi 2B<br/>EveLog (Rust)"]
```

| Task | Core | Priority | Stack (Bytes) | Role |
| --- | :---: | :---: | :---: | --- |
| `doorTask` | **1** | **3** | `4096` | Debounces magnetic reed switch (`50 ms`), triggers immediate breach state if armed and open. Stays active in RAM during OTA. |
| `buzzerTask` | **1** | **3** | `4096` | Owns `GPIO 25` exclusively; arbitrates breach alarms (`180 s` cap) over outage beeps over queued chirps. Stays active during OTA. |
| `sensorTask` | **1** | `1` | `6144` | Polls DHT22 (`GPIO 4`) and BMP280 (`I2C 21/22`, `0x76`) every `2.5 s` with 5-sample median filters, emits `telemetry.dht22` and `telemetry.bmp280` every `60 s`, pauses during OTA. |
| `displayTask` | **1** | `1` | `4096` | Alternates `3 s` 12-hour IST clock (guarded by `isTimeSynced()`) and `3 s` DHT22 temperature (`--°C` on fault), `Lost`/`conn` during ISP events, and static `otA ` during OTA. |
| `netWatchdogTask` | **0** | **2** | `8192` | Sole Wi-Fi owner (`WIFI_POWER_11dBm`, `6 s` to `60 s` backoff, `WIFI_ASSOC_GRACE_MS = 12000`). Probes TCP:443 first (`1.1.1.1`, `8.8.8.8`, `9.9.9.9`), then DNS:53 fallbacks with sticky `last_good_target`. |
| `httpd` | **0** | **2** | `8192` | `esp_http_server` (`5 s` socket timeouts) serving `/health`, `/status` (`1024 B` buffer), `/arm`, `/disarm`, `/silence`, `/reboot`, and raw-binary `POST /update` OTA. |
| `telemetryTask` | **0** | `1` | `8192` | Drains `g_alert_queue` before `g_telem_queue` using `xQueuePeek` with poison-message protection; pauses during OTA. |
| `controlTask` | **0** | `1` | `6144` | Runs the `115200` baud Serial CLI (bounded `200 ms` `writeSerialLine()`) and coordinates safe deferred reboots. |

### Mutexes, Dual Queues, BMP280, and OTA Hardening on WROOM

On an ESP32 with roughly 300 KB of usable heap and hardware registers shared between two cores, a missing lock causes torn display frames, stray beeps, or Guru Meditation panics.

1. `g_state_mux` guards `SystemState`, and tasks copy fields into stack locals before slow I/O. `g_prefs_mux` serializes NVS writes (lock order `g_prefs_mux -> g_state_mux`) and writes flash only when `armed` differs from `g_saved_armed`. `g_log_mux` keeps UART output from interleaving, and `TM1637Driver::_mux` serializes dirty-checked CLK/DIO writes on `GPIO 27/26`. All four use `xSemaphoreCreateMutex()` for priority inheritance.

2. Only `buzzerTask` writes to `GPIO 25`. Routine feedback enters `g_chirp_queue` (`8` slots). Breach alarms flush queued chirps, sleep in slices of `25 ms` or less so state changes take effect promptly, and cap at `180 s`. Outage and restore beeps stay gated on `!isOtaInProgress()`.

3. `v1.4.1` splits the old single queue into `g_alert_queue` (`16 × 320 B`) and `g_telem_queue` (`64 × 320 B` for `telemetry.dht22` and `telemetry.bmp280`). `telemetryTask` peeks `g_alert_queue` first and skips queuing telemetry while offline. Transport errors (`code < 0`) and `502`/`503`/`504`/`408`/`429` retry with `1 s` to `15 s` backoff (`http.setReuse(false)`). Permanent `4xx` responses drop immediately. If a `500` or `3xx` repeats 5 times, it drops at most one suspected poison event per outage window until the next `2xx` succeeds.

4. `initBmp280()` checks chip ID (`0x56`/`0x57`/`0x58`, warning on a `0x60` BME280) and sets `MODE_NORMAL` (`SAMPLING_X2` temp, `SAMPLING_X16` pressure, `FILTER_X4`, `STANDBY_MS_1000`) to reduce self-heating and avoid `MODE_FORCED` wait loops. It computes QNH sea-level pressure (`sea_level_hpa`) and barometric altitude (`altitude_m`) from `BMP280_REF_NAME` and `BMP280_REF_ELEVATION_M` (`1013.25 hPa` ISA standard), logs `temp_delta_c = bmp_temp_c - dht_temp_c` with a warning at `>= 2.0 °C`, and emits `sensor.fault` / `sensor.recovered` after 6 consecutive failures (`bmp_err`: `OK`, `NO_ACK`, `BAD_CHIPID`, `INIT_FAIL`, `BAD_MODE`, `RANGE`). I2C recovery is rate limited to once every `5000 ms`, pulsing SCL up to 9 times before issuing a STOP condition.

5. Flashing once over USB with `No FS 4MB (2MB APP x2)` enables LAN updates via `POST /update` (`<Update.h>`, `4096 B` streaming buffer). It checks Bearer auth in constant time before reading bytes or touching flash (`401`), rejects `multipart/*` (`415`), empty bodies (`400`), oversized binaries (`413`), busy/rebooting conflicts (`409`), and uploads over `90 s` (`408`). Using `std::atomic<bool> g_ota_in_progress` and `portMAX_DELAY`-locked `tryBeginOta()` / `scheduleReboot()`, the board pauses `sensorTask`, `telemetryTask`, and `netWatchdogTask`, shows static `otA `, keeps `doorTask` and `buzzerTask` active in RAM, and commits the reboot before replying `200 OK`.

6. Log lines, event slots (`320 B`), and HTTP buffers (`1024 B` for `/status`) use fixed arrays to avoid dynamic `String` churn. All seven worker tasks register with `esp_task_wdt` (`30 s` timeout, `trigger_panic = true`), and `btStop()` frees RAM and saves roughly 15 to 20 mA. Recording `esp_reset_reason()` in `system.boot` separates normal power-on (`1`), software reboot (`3`), panic (`4`), Task Watchdog (`6`), and brownout (`9`), which helped diagnose an earlier case where the TM1637 kept showing the last temperature frame from its internal RAM while Core 1 was stalled.

Observed `v1.4.1` build and runtime footprint (`No FS 4MB (2MB APP x2)`):
- Flash: `1,208,317 / 2,031,616 B` (59%)
- RAM: `54,572 / 327,680 B` (16%, `123,104 B` min free heap post-boot; all task stack HWMs have `> 2.7 KB` free)

---

## Phase 4: EveLog, a Lightweight Rust Event Ingestion Daemon

Once the ESP32-WROOM-32 ran on its own, it needed somewhere durable to send events. Writing continuously to ESP32 flash wears it out and ties history to the board. Running InfluxDB, Telegraf, and Grafana on a 1 GB RAM Raspberry Pi 2B already hosting MiniDLNA, Transmission, miniserve, MicroBin, AriaNg, and DietPi-Dashboard (under 100 MB combined) would use far more memory and SD writes than a handful of door events and two telemetry readings per minute justify.

I built **[EveLog](https://github.com/viruchith/EveLog)** (`evelog` v0.4.0, GPL-3.0): a single-binary, device-agnostic HTTP event logger in **Rust** (2021 edition) using **Axum 0.7** and **Tokio 1**, cross-compiled for the Pi 2B (`armv7-unknown-linux-gnueabihf`) with `cargo-zigbuild` (`deploy/cross-compile.sh`).

### Single-Writer Actor and Optional Fan-Out

Disk writes in EveLog stay sequential, RAMlog-safe, and separate from network I/O:

```mermaid
flowchart TD
    Clients["ESP32-WROOM / ESP32-C3 / LAN Scripts"] -->|"POST /events (Bearer Token)"| Auth["require_bearer_auth<br/>(subtle::ConstantTimeEq)"]
    Clients -->|"GET /health"| Health["health_check (200 OK)"]
    Auth --> Limit["DefaultBodyLimit (<= 64 KB)"]
    Limit --> Validate["JSON Parse + IncomingEvent::validate<br/>(device/type 1..64 chars)"]
    Validate -->|"1. try_send (bounded mpsc: 1024)<br/>Returns 503 if full"| Writer["WriterActor Task<br/>(No mutexes / No file locks)"]
    Validate -.->|"2. Optional SSE Broadcast"| SSE["GET /events/stream (SSE)"]
    Validate -.->|"3. Optional non-blocking mpsc"| WH["Webhook Worker<br/>(HMAC-SHA256 + retries)"]
    Validate -.->|"4. Optional non-blocking mpsc"| MQ["MQTT Publisher<br/>(rumqttc + rustls TLS)"]
    Writer -->|"append + flush"| JSONL["log_dir/events_YYYY-MM-DD.jsonl"]
    Writer -->|"telemetry.env & csv_mirrors"| CSV["log_dir/telemetry_*.csv"]
    Pruner["Retention Pruner<br/>(startup + hourly)"] -->|"Strict filename YYYY-MM-DD<br/>default: 35 days"| JSONL
    Pruner -->|"Strict filename YYYY-MM-DD"| CSV
```

### Request Lifecycle (`POST /events`)

```mermaid
sequenceDiagram
    participant E as ESP32 Client
    participant A as Auth Middleware
    participant H as ingest_event (Axum)
    participant Q as Bounded mpsc (1024)
    participant W as WriterActor
    participant D as Persistent ext4 Disk

    E->>A: POST /events + Authorization: Bearer <token>
    alt Missing or invalid token
        A-->>E: 401 Unauthorized
    else Constant-time match
        A->>H: Attach AuthenticatedClient label
        alt Body > max_body_bytes (64 KB)
            H-->>E: 413 Payload Too Large
        else Malformed JSON / invalid schema
            H-->>E: 400 Bad Request
        else Valid IncomingEvent
            H->>H: Stamp received_at_utc & received_at_local (RFC 3339)
            H->>Q: try_send(StoredEvent)
            alt Queue full or closed
                H-->>E: 503 Service Unavailable
            else Enqueued
                H-->>E: 202 Accepted
                Q->>W: recv()
                W->>D: Append JSONL + flush()
                opt telemetry.env or configured csv_mirrors
                    W->>D: Write CSV header (if len == 0) + RFC 4180 row + flush()
                end
            end
        end
    end
```

### Design Choices in EveLog

Line-by-line citations live in [`TECHNICAL.md`](https://github.com/viruchith/EveLog/blob/main/TECHNICAL.md):

- [`src/config.rs`](https://github.com/viruchith/EveLog/blob/main/src/config.rs) defaults `log_dir` to `/home/dietpi/evelog/logs` on persistent `ext4` rather than `/var/log` or `/tmp`. At startup, EveLog runs `create_dir_all`, writes `.evelog-write-probe-<pid>`, and deletes it before binding the TCP listener so broken paths fail right away.
- [`src/api.rs`](https://github.com/viruchith/EveLog/blob/main/src/api.rs) calls `state.tx.try_send(stored)` instead of `.send().await`. When the microSD card stalls or traffic spikes, Tokio workers keep moving, memory stays capped at `queue_capacity * size_of::<StoredEvent>()`, and clients get `503 Service Unavailable` to retry later.
- [`src/writer.rs`](https://github.com/viruchith/EveLog/blob/main/src/writer.rs) lets only `WriterActor` hold open file handles for `events_YYYY-MM-DD.jsonl`, legacy `telemetry_YYYY-MM-DD.csv`, and custom `[csv_mirrors]` (`telemetry_<slug>_YYYY-MM-DD.csv`). Writes flush immediately, I/O errors clear cached handles so the next event reopens them, and `SIGINT`/`SIGTERM` drops the `mpsc::Sender` so `WriterActor` drains remaining queued events before exiting.
- [`src/retention.rs`](https://github.com/viruchith/EveLog/blob/main/src/retention.rs) matches strict 10-byte ASCII `YYYY-MM-DD` dates in known filenames rather than `mtime`, which shifts during backups and copies. Cutoff math is overflow safe (default `35` days) and ignores unrelated files and subdirectories.
- [`src/auth.rs`](https://github.com/viruchith/EveLog/blob/main/src/auth.rs) requires an exact `"Bearer "` prefix, checks every configured token with `subtle::ConstantTimeEq` without early exit, and runs outside `DefaultBodyLimit` so unauthenticated callers get `401` before the body is read. Named tokens under `[auth_tokens]` are unbound to the payload's `device` field, so `esp32-c3-bed-01` can rotate or be revoked without touching `esp32-hall-01`. Custom `Debug` impls on `ClientToken` and `Config` always print `"<redacted>"`.
- [`deploy/evelog.service`](https://github.com/viruchith/EveLog/blob/main/deploy/evelog.service) runs unprivileged as `dietpi` with restricted filesystem access:

```ini
[Service]
Type=simple
User=dietpi
Group=dietpi
ExecStart=/usr/local/bin/evelog --config /home/dietpi/evelog/config.toml
Restart=on-failure
RestartSec=3
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ReadWritePaths=/home/dietpi/evelog/logs
```

- [`LISTENERS.md`](https://github.com/viruchith/EveLog/blob/main/LISTENERS.md) covers three optional fan-out outputs, all off by default in `v0.4.0` and triggered only after an event enters the writer queue: SSE at `GET /events/stream` (`?device=`, `?type=`, `?type_prefix=`, `?min_severity=`, subscriber caps, and `event: lagged` notices), HTTP webhooks signed with HMAC-SHA256 (`X-EveLog-Signature-256: sha256=<hex>`) with optional Bearer auth and exponential backoff, and MQTT via `rumqttc` with pure-Rust `rustls` TLS and topic sanitization (blocking `/`, `+`, `#`, whitespace, and control characters).

### Splitting DHT22 and BMP280 With `[csv_mirrors]`

When both boards gained BMP280 barometers, I renamed the old generic `telemetry.env` event type to `telemetry.dht22` and added `telemetry.bmp280`. With EveLog's config-driven `[csv_mirrors]` (added in `v0.3.0`), routing them into separate daily CSV files (`telemetry_dht22_YYYY-MM-DD.csv` and `telemetry_bmp280_YYYY-MM-DD.csv`) took only TOML, without recompiling:

```toml
[csv_mirrors]
"telemetry.dht22"  = ["temp_c", "humidity_pct", "rssi"]
"telemetry.bmp280" = ["temp_c", "pressure_hpa", "sea_level_hpa", "altitude_m", "ref", "dht_temp_c", "temp_delta_c", "rssi"]
```

A pair of real payloads arriving from the ESP32-C3 or WROOM-32 looks like this:

```json
{
  "device": "esp32-c3-bed-01",
  "type": "telemetry.dht22",
  "severity": "info",
  "data": { "temp_c": 24, "humidity_pct": 55.2, "rssi": -58 }
}
```

```json
{
  "device": "esp32-c3-bed-01",
  "type": "telemetry.bmp280",
  "severity": "info",
  "data": {
    "temp_c": 24.6,
    "pressure_hpa": 916.4,
    "sea_level_hpa": 1013.8,
    "altitude_m": 841.2,
    "ref": "local_ref",
    "dht_temp_c": 24.0,
    "temp_delta_c": 0.6,
    "rssi": -58
  }
}
```

EveLog stamps server-side `received_at_utc` and `received_at_local` RFC 3339 timestamps on receipt, which keeps timelines accurate even if a freshly booted board has not synced NTP yet.

---

## Phase 5: ESP32-C3 Super Mini (`v1.3.4`): Soldering, BMP280 Y-Splice, RMT RX, and Single-Core Firmware

After the hall monitor stabilized on the WROOM-32, I built a compact internet and environment monitor for my bedroom (`esp32-c3-bed-01`) using an **ESP32-C3 Super Mini**: a thumb-sized USB-C board running a **single-core 32-bit RISC-V (RV32IMC) CPU**.

### Soldering, One Dead Board, and Power Fixes

Unlike the breadboard-ready 38-pin WROOM DevKit, the ESP32-C3 Super Mini arrived with unsoldered header pins. I had to learn basic soldering: setting iron temperature, tinning the tip, heating pad and pin together, checking for clean joints, and catching solder bridges.

On the first test run, exposed wires touched and shorted Board #1 dead. From then on, I insulated exposed joints with heat-shrink, kept loose jumper bundles off conductive surfaces, checked `3V3`-to-`GND` continuity before plugging in USB, and left strapping pins (`GPIO 2`, `GPIO 8`, `GPIO 9`) unconnected.

Board #2 booted after careful soldering, then ran into frequent reboots and repeated DHT22 sensor faults. Narrowing it down took separating wiring and power issues from code issues. I replaced the suspect jumper wires (loose contact resistance breaks open-drain DHT22 reads and drops voltage) and switched to a clean, dedicated USB power adapter so Wi-Fi TX spikes stopped browning out the onboard LDO regulator. I also learned later that `WIFI_POWER_8_5dBm` was too weak at `-60` to `-67 dBm` RSSI, so the current firmware uses `WIFI_POWER_13dBm` for reliable association (with a note to drop to `11` or `8.5 dBm` if unstable at close range).

The current firmware is `v1.3.4` (`3,262` lines in [`ESP32C3MiniInternetTemperatureMonitor.ino`](https://github.com/viruchith/HomeIOTScripts/blob/main/ESP32Scripts/ESP32C3MiniInternetTemperatureMonitor.ino), documented in [`esp32-c3-mini-temperature-monitor-maintenance-guide.md`](https://github.com/viruchith/HomeIOTScripts/blob/main/ESP32Scripts/esp32-c3-mini-temperature-monitor-maintenance-guide.md)).

### Bedroom Monitor Pinout and Parallel I2C Y-Splice Wiring

To add barometric pressure without losing the OLED on the compact C3 Super Mini, both the **SSD1306 OLED (`0x3C`)** and **BMP280 (`0x76`)** share `GPIO 3 (SDA)` and `GPIO 4 (SCL)` in parallel using soldered, heat-shrink-insulated Y-splices:

| Peripheral | Interface | ESP32-C3 Pin(s) | Notes |
| --- | --- | --- | --- |
| **0.96" SSD1306 OLED** (128×64, Blue) | Shared I2C (`400 kHz`, `0x3C`) | `SDA = GPIO 3`, `SCL = GPIO 4` | Parallel Y-splice with BMP280; `Wire.setTimeOut(50)` |
| **BMP280 barometer** (6-pin, `0x76`) | Shared I2C (`400 kHz`, `0x76`) | `SDA = GPIO 3`, `SCL = GPIO 4`, `CSB = 3V3`, `SDO = GND` | Strictly 3.3 V logic; do not connect `CSB` to `5V` |
| **DHT22** (3-pin) | Open-drain 1-wire (`RMT RX`) | `DAT = GPIO 5` | `driver/rmt_rx.h` hardware capture; zero IRQ masking |
| **4-pin RGB LED** | PWM (`analogWrite`) | `R = GPIO 6`, `G = GPIO 7`, `B = GPIO 10` | Solid green online, 400 ms blinking red offline, solid blue during OTA |
| **Strapping pins** | Unconnected | `GPIO 2`, `GPIO 8`, `GPIO 9` | Left floating for safe boot and USB flashing |

```text
ESP32-C3 Super Mini            OLED (0x3C)         BMP280 (0x76)
-------------------            -----------         -------------
   GPIO 3 (SDA) -------+--------> SDA
                       +---------------------------> SDA

   GPIO 4 (SCL) -------+--------> SCL
                       +---------------------------> SCL

   3V3 ----------------+--------> VCC
                       +---------------------------> VCC
                       +---------------------------> CSB  (locks I2C mode)

   GND ----------------+--------> GND
                       +---------------------------> GND
                       +---------------------------> SDO  (sets addr 0x76)
```

![ESP32-C3 Super Mini Bedroom Environment and Barometric Monitor Wiring Diagram](../../assets/blog/esp32-c3-mini-temperature-monitor-circuit.svg)

*Source schematic (`v1.3.4` parallel I2C): [`esp32-c3-mini-temperature-monitor-circuit.svg`](https://github.com/viruchith/HomeIOTScripts/blob/main/ESP32Scripts/esp32-c3-mini-temperature-monitor-circuit.svg) in `HomeIOTScripts`.*

### Running FreeRTOS on a Single Core

On the dual-core WROOM-32, Wi-Fi and lwIP stay on Core 0 while sensors and the display run on Core 1. On the ESP32-C3, everything shares **Core 0**: the FreeRTOS kernel, Wi-Fi/lwIP, USB-Serial-JTAG CDC, timers, ISRs, shared I2C transactions, HTTP/OTA uploads, and DHT22 capture. Seven tasks (six app tasks plus `httpd`) coordinate through three mutexes, two priority queues, and an atomic OTA flag:

```mermaid
flowchart TD
    subgraph Prio2["Priority 2 Tasks (Core 0 — Supervision, RMT & OTA)"]
        S["sensorTask<br/>5120 B | 2.5s cadence"]
        L["ledTask<br/>3072 B | 40ms cadence"]
        N["netWatchdogTask<br/>8192 B | 5s / 0.5s"]
        H["httpd (esp_http_server)<br/>8192 B | Port 80 / OTA"]
    end

    subgraph Sync["Synchronization & IPC Primitives (Core 0)"]
        IM["g_i2c_mux (Mutex)<br/>Wire, OLED, BMP280"]
        SM["g_state_mux (Mutex)<br/>Priority Inheritance"]
        LM["g_log_mux (Mutex)<br/>USB CDC (TX TO=0)"]
        AQ["g_alert_queue<br/>16 x 320 B (High Priority)"]
        TQ["g_telem_queue<br/>64 x 320 B (Low Priority)"]
        OTA["g_ota_in_progress<br/>std::atomic bool"]
        WDT["ESP Task WDT<br/>30s | idle_core_mask = 0"]
    end

    subgraph Prio1["Priority 1 Tasks (Core 0 — Bulk I/O & UI)"]
        D["displayTask<br/>5120 B | 4 fps OLED"]
        T["telemetryTask<br/>8192 B | Dual-Queue HTTP"]
        C["controlTask<br/>6144 B | Serial CLI"]
    end

    S --> IM
    S --> SM
    S -->|"telemetry.dht22 / bmp280"| TQ
    S -->|"sensor.fault / recovered"| AQ
    N --> SM
    N -->|"wifi / net alerts"| AQ
    H --> OTA
    H --> AQ
    L --> SM
    D --> IM
    D --> SM
    T --> SM
    AQ -->|"1. Peek/Pop First"| T
    TQ -->|"2. Peek/Pop When Alert Q Empty"| T
    C --> SM
    C -->|"system.reboot"| AQ
    C --> LM
    S -.-> WDT
    L -.-> WDT
    N -.-> WDT
    D -.-> WDT
    T -.-> WDT
    C -.-> WDT
```

#### 1. Moving From Bit-Banged Critical Sections to RMT RX (`readDht22Safe`)

Stock DHT libraries often mask interrupts for 10 to 80 ms on reads or timeouts. My earlier open-drain bit-banged driver on the C3 cut that window to ~4.5 ms using `portENTER_CRITICAL`. In `v1.3.x`, I handed DHT22 pulse capture to the ESP-IDF **RMT RX** peripheral (`driver/rmt_rx.h`) ([lines 519-574](https://github.com/viruchith/HomeIOTScripts/blob/main/ESP32Scripts/ESP32C3MiniInternetTemperatureMonitor.ino#L519-L574)) so interrupts stay enabled throughout:

```cpp
// 1. Non-blocking idle check with RTOS yields
bool idle_high = false;
for (int i = 0; i < 20; ++i) {
  if (gpio_get_level(pin) == 1) { idle_high = true; break; }
  vTaskDelay(pdMS_TO_TICKS(1));
}
if (!idle_high) return DHT_ERR_STUCK_LOW;

// 2. Host start pulse (~1.2 ms LOW) with RMT disabled
gpio_set_level(pin, 0);
delayMicroseconds(1200);

// 3. Arm RMT RX BEFORE releasing line so the first edge is never missed
xSemaphoreTake(g_dht_rx_sem, 0);
g_dht_rx_syms = 0;
rmt_enable(g_dht_rx_chan);

rmt_receive_config_t rx_conf = {};
rx_conf.signal_range_min_ns = 3000;   // Ignore <3 us glitches
rx_conf.signal_range_max_ns = 250000; // End frame after 250 us idle

rmt_receive(g_dht_rx_chan, g_dht_rmt_buf, sizeof(g_dht_rmt_buf), &rx_conf);
gpio_set_level(pin, 1); // Release open-drain line to pull-up immediately

// Wait up to 20 ms via binary semaphore (no interrupt masking!)
bool got_rx = (xSemaphoreTake(g_dht_rx_sem, pdMS_TO_TICKS(20)) == pdTRUE);
rmt_disable(g_dht_rx_chan);
```

A streaming decoder (`nextRmtPulse()`, [line 498](https://github.com/viruchith/HomeIOTScripts/blob/main/ESP32Scripts/ESP32C3MiniInternetTemperatureMonitor.ino#L498)) parses the captured symbols in place, dropping the old 512 B stack pulse buffer. `DhtErr` now has 14 states (adding `RMT_INIT`, `RMT_RECV`, `RMT_TIMEOUT`, and `RMT_SYMS`) so `sensor.fault` events pinpoint whether a failure happened in hardware capture, line wiring, or checksum verification.

#### 2. Shared I2C Bus Arbitration (`g_i2c_mux`) and Lock Hierarchy

With both the OLED and BMP280 sharing `GPIO 3/4` at `400 kHz`, lock acquisition follows one order: `g_i2c_mux` (guards `Wire`, `g_oled`, `g_bmp`, `g_i2c_bus_ready`, `g_i2c_bus_epoch`), then `g_state_mux` (`g_state`), then `g_log_mux` (`Serial`).

Tasks never nest locks in reverse or call `LOG*()` or `emitEvent()` while holding `g_i2c_mux` or `g_state_mux`. Acquire timeouts stay bounded (`I2C_MUX_DISPLAY_WAIT_MS = 150`, `I2C_MUX_SENSOR_WAIT_MS = 250`). `shouldRecoverSharedBusLocked()` resets the bus only when SDA is stuck LOW or the peer device also fails ACK, and recovery is rate limited by `I2C_BUS_RECOVER_MIN_MS = 5000` so one loose sensor does not thrash the healthy display. Each recovery increments `g_i2c_bus_epoch` so both `sensorTask` and `displayTask` re-initialize their device. If `BMP_ERR_BUS_BUSY` hits `24` consecutive skips (~60 s), `sensorTask` escalates it to a BMP280 fault.

#### 3. Task Watchdog (`idle_core_mask = 0`), Single-Owner Wi-Fi, and Non-Blocking USB CDC

On ESP-IDF 5.0 and newer, leaving Core 0's idle task inside the Task Watchdog mask triggers false panics whenever Wi-Fi, OLED frames, and HTTP/OTA transfers briefly saturate the core. Setting `idle_core_mask = 0` (`30 s` timeout, `trigger_panic = true`) while registering all six application tasks directly catches real hangs without false resets.

`netWatchdogTask` remains the sole Wi-Fi owner (`WiFi.setAutoReconnect(false)`, `WiFi.persistent(false)`, `WIFI_ASSOC_GRACE_MS = 12000`, `6 s` to `60 s` backoff, `WIFI_PROBE_SETTLE_MS = 400`, `WIFI_POST_SETTLE_MS = 1500`). Probes try **TCP:443 first** (`1.1.1.1`, `8.8.8.8`, `9.9.9.9`) to bypass ISP port-53 filtering, with DNS:53 fallbacks (`1.1.1.1`, `8.8.8.8`). Under `#if ARDUINO_USB_CDC_ON_BOOT`, `Serial.setTxTimeoutMs(0)` and a `200 ms` bounded `writeSerialLine()` mutex wait stop detached headless USB sessions from blocking Core 0 tasks holding `g_log_mux`.

#### 4. Dual Queues, Raw-Binary OTA, and Two-Page Anti-Burn-In OLED UI

Like the WROOM, the C3 uses `g_alert_queue` (`16 × 320 B`) ahead of `g_telem_queue` (`64 × 320 B`) with poison-message protection (`HTTP_5XX_MAX_RETRIES = 5`), deferred reboots (500 to 2000 ms), and an `esp_http_server` task (`httpd`, `8192 B`, prio 2) serving raw-binary `POST /update` OTA (`4096 B` buffer, `90 s` cap, solid blue RGB LED, and static `OTA ...` OLED frame while sensor/telemetry/watchdog loops pause).

For display longevity, the OLED alternates **5 s Temp/Humidity** and **5 s Barometric Pressure** (`955` to `1015 hPa` radial gauge with dirty-checking so unchanged frames are skipped over I2C). Anti-burn-in runs a 12-point pixel orbit (`dx ∈ [-2..2], dy ∈ [-1..1]`) every `60 s`, swaps rows with a checkerboard curtain wipe every `5 min`, retries its daytime-only full-panel invert flash via `invert_pending` if `g_i2c_mux` times out, and dims contrast from `0x60` to `0x18` between `22:00` and `06:30 IST` once NTP syncs.

Observed `v1.3.4` build and runtime footprint (`No FS 4MB (2MB APP x2)`):
- Flash: `1,329,993 / 2,031,616 B` (65%)
- RAM: `41,404 / 327,680 B` (12%, `108,456 B` min free heap post-boot; all task stack HWMs have `> 2.2 KB` free)

```mermaid
stateDiagram-v2
    [*] --> BootProbing: Task Start (ever_online = false)
    BootProbing --> BootProbing: Probe fail (500ms, RGB blinking RED)
    BootProbing --> Online: TCP:443/53 OK (emit net.restored if uptime >= 30s)

    Online --> Online: Probe OK (sleep 5000ms)
    Online --> ProbeFailed: Probe fail (1/3 or 2/3)
    ProbeFailed --> Online: Next probe OK
    ProbeFailed --> ProbeFailed: Probe fail (< 3/3)
    ProbeFailed --> GracePeriod: 3/3 fails (record first_fail_ms)

    GracePeriod --> Online: Recovered within 5000ms
    GracePeriod --> OutageConfirmed: Still failing (internet_up=false, emit net.lost)

    OutageConfirmed --> OutageConfirmed: Poll 500ms (RGB blinking RED + Wi-Fi backoff)
    OutageConfirmed --> Online: Probe OK (emit net.restored + downtime_s)
```

---

## Phase 6: 3D-Printed Enclosures (`3dprints/`)

After losing the first ESP32-C3 board to exposed wires, I moved the finished boards and Y-splices off open desks into enclosures. The STL files for all three nodes live under [`HomeIOTScripts/3dprints/`](https://github.com/viruchith/HomeIOTScripts/tree/main/3dprints):

| Target Hardware | STL Files |
| --- | --- |
| **ESP32-C3 Super Mini** | [`esp32-c3-super-mini-base.stl`](https://github.com/viruchith/HomeIOTScripts/blob/main/3dprints/esp32-c3-super-mini/esp32-c3-super-mini-base.stl), [`esp32-c3-super-mini-lid-2-holes.stl`](https://github.com/viruchith/HomeIOTScripts/blob/main/3dprints/esp32-c3-super-mini/esp32-c3-super-mini-lid-2-holes.stl) |
| **ESP32-WROOM-32 (38-Pin)** | [`ESP32_wroom_bottom_case.stl`](https://github.com/viruchith/HomeIOTScripts/blob/main/3dprints/esp32-wroom-38-pin/ESP32_wroom_bottom_case.stl), [`ESP32_wroom_case_top.stl`](https://github.com/viruchith/HomeIOTScripts/blob/main/3dprints/esp32-wroom-38-pin/ESP32_wroom_case_top.stl) |
| **Raspberry Pi 2 Model B** | [`__raspi_bottom__1_05-RP3BP.STL`](https://github.com/viruchith/HomeIOTScripts/blob/main/3dprints/RPI2ModelB/__raspi_bottom__1_05-RP3BP.STL), [`__raspi_top_1_06A-3BP_DEEP.STL`](https://github.com/viruchith/HomeIOTScripts/blob/main/3dprints/RPI2ModelB/__raspi_top_1_06A-3BP_DEEP.STL), [`__raspi_module_1_01-SNAP-IN FAN.STL`](https://github.com/viruchith/HomeIOTScripts/blob/main/3dprints/RPI2ModelB/__raspi_module_1_01-SNAP-IN%20FAN.STL) |

---

## Three Generations Compared

| Dimension | Pi 2B (Python Monolith) | ESP32-WROOM-32 (`v1.4.1`) | ESP32-C3 Super Mini (`v1.3.4`) |
| --- | --- | --- | --- |
| **Role Today** | Runs **DietPi**, MiniDLNA, Transmission, miniserve, MicroBin, AriaNg, DietPi-Dashboard & **EveLog (Rust)** | Hall Door, Temp, Barometric & Internet Monitor (`esp32-hall-01`) | Bedroom Temp, Barometric & Internet Monitor (`esp32-c3-bed-01`) |
| **CPU / Cores** | Quad-core ARMv7 (Linux) | Dual-core Xtensa LX6 (Core 0 + Core 1) | Single-core RISC-V RV32IMC (Core 0 only) |
| **Firmware / Runtime** | Python on Linux | C++ / FreeRTOS (`2,473` lines) | C++ / FreeRTOS (`3,262` lines) |
| **Sensors** | DHT22 + reed switch | DHT22 (`GPIO 4`), BMP280 (`I2C 21/22`, `0x76`), reed (`GPIO 32`) | DHT22 (`GPIO 5` RMT RX), BMP280 (`I2C 3/4`, `0x76`) |
| **DHT22 Capture** | User-space library | Adafruit `DHT` + 5-sample median | ESP-IDF `driver/rmt_rx.h` (zero IRQ masking) + 14-state `DhtErr` |
| **Local Display / Alert** | 7-seg + active buzzer | TM1637 (`GPIO 27/26`) + active buzzer (`GPIO 25`) | SSD1306 OLED (`0x3C`, 5 s Env / 5 s Pressure) + PWM RGB LED |
| **Event Queues** | Local / ad-hoc | Alert (`16 × 320 B`) > Telemetry (`64 × 320 B`), poison guard | Alert (`16 × 320 B`) > Telemetry (`64 × 320 B`), poison guard |
| **OTA Updates** | SSH / `apt` | `esp_http_server` raw-binary `POST /update` (`No FS 4MB`) | `esp_http_server` raw-binary `POST /update` (`No FS 4MB`) |
| **Watchdog Strategy** | OS / systemd | `esp_task_wdt` (`30 s`, 7 app tasks) | `esp_task_wdt` (`30 s`, `idle_core_mask = 0`, 6 app tasks) |
| **Wi-Fi Config** | Linux / DietPi | Sole owner, `11 dBm`, TCP:443 probes first | Sole owner, `13 dBm`, TCP:443 probes first |
| **Footprint** | `< 100 MB` RAM (all Pi services) | Flash `59%`, RAM `16%` (`123 KB` min heap) | Flash `65%`, RAM `12%` (`108 KB` min heap) |
| **Enclosure** | `3dprints/RPI2ModelB/` (+ fan) | `3dprints/esp32-wroom-38-pin/` | `3dprints/esp32-c3-super-mini/` |

---

## Practical Checklist for Hobbyists and Homelabbers

### Hardware, Wiring, and Power
1. Check `3V3`-to-`GND` continuity with a multimeter after soldering any board like the ESP32-C3 Super Mini, before applying USB power. A multimeter costs less than replacing a shorted board.
2. Suspect power and wires before blaming code. Frequent ESP32 reboots and DHT22 faults usually come from weak USB hubs, thin cables, loose dupont jumpers, or missing pull-up resistors. Check `esp_reset_reason()` (`9` indicates a brownout).
3. Wire BMP280 modules strictly at `3.3 V`: tie `CSB` to `3V3` (never `5V`) to lock I2C mode and `SDO` to `GND` for `0x76`. On the 38-pin WROOM-32, keep `GPIO 21/22` for hardware I2C and avoid flash pins `GPIO 6` to `11`.
4. Leave ESP32-C3 strapping pins (`GPIO 2`, `GPIO 8`, `GPIO 9`) unconnected to avoid boot loops and failed flashes.
5. Unplug USB power before moving jumpers on `3V3`, `GND`, or GPIO, and enclose finished boards so exposed splices cannot short on a desk.

### Embedded Firmware (ESP32, FreeRTOS, and OTA)
6. Use `xSemaphoreCreateMutex()` for priority inheritance, follow one strict lock order (`g_i2c_mux -> g_state_mux -> g_log_mux` on the C3; `g_prefs_mux -> g_state_mux` on the WROOM), and release locks before I2C calls, logging, or HTTP requests.
7. On single-core MCUs like the ESP32-C3, prefer hardware peripherals like `driver/rmt_rx.h` over interrupt-masking bit-banging so Wi-Fi and FreeRTOS ticks keep running.
8. Guard shared I2C buses with a mutex and rate limit recovery (`5000 ms`), triggering a full reset only when SDA is stuck LOW or both devices fail ACK.
9. Pair `xQueuePeek()` with dual queues (`alert` ahead of `telemetry`) and poison-message protection so brief backend restarts never drop alerts and one bad `500` payload cannot stall the queue forever.
10. Flash both boards once over USB with `No FS 4MB (2MB APP x2)` (`PartitionScheme=no_fs`) so future updates can go over LAN via `curl --data-binary` (not `-F` multipart) to `POST /update`. Under USB CDC on headless nodes, set `Serial.setTxTimeoutMs(0)` so detached hosts cannot stall loggers holding `g_log_mux`.
11. Call `btStop()` if Bluetooth is unused, keep hot loops free of dynamic `String` allocations, and report `uxTaskGetStackHighWaterMark()` from `/status`.

### Edge Backend (Raspberry Pi and DietPi)
12. Do not write persistent IoT logs under `/var/log` or `/tmp` on DietPi. Run `df -Th <log_dir>` to confirm it sits on `ext4` rather than `tmpfs`.
13. Separate HTTP ingestion from disk I/O with a bounded `mpsc` channel, `try_send`, and a single-writer actor so microSD stalls return `503` backpressure instead of stalling workers. Use `[csv_mirrors]` to split new event types like `telemetry.dht22` and `telemetry.bmp280` into separate daily CSV files without recompiling.

---

## FAQ

**Why keep both a DHT22 and a BMP280 on each ESP32?**
The BMP280 measures barometric pressure (and calculates QNH sea-level pressure and altitude) while providing a second independent temperature reading to cross-check the DHT22 (`temp_delta_c`). The DHT22 still supplies relative humidity, which the BMP280 does not measure.

**Why switch the ESP32-C3 DHT22 driver to RMT RX instead of keeping a short critical section?**
A critical section on a single-core ESP32-C3 masks interrupts for about 4.5 ms during every successful read. Handing pulse timing to the hardware RMT RX peripheral (`driver/rmt_rx.h`) avoids interrupt masking and decodes symbols in place via `nextRmtPulse()` with a binary semaphore wake-up.

**Why did `POST /update` reject my firmware upload with HTTP `415` or `413`?**
`415` means the client sent `multipart/form-data` (`curl -F`) instead of a raw binary body (`curl --data-binary` with `Content-Type: application/octet-stream`). `413` means the binary exceeds the OTA slot size, usually because the board was not flashed initially with the `No FS 4MB (2MB APP x2)` partition scheme.

**Why probe TCP port `443` before DNS port `53`?**
Some local ISPs intercept, drop, or throttle outbound TCP port `53` traffic, causing false outage alarms. Probing `1.1.1.1:443`, `8.8.8.8:443`, and `9.9.9.9:443` first avoids those false positives while keeping DNS:53 as a fallback.

**Why write EveLog in Rust instead of running InfluxDB and Grafana on the Pi 2B?**
On a 1 GB RAM Pi 2B already running MiniDLNA, Transmission, miniserve, MicroBin, AriaNg, and DietPi-Dashboard under 100 MB of RAM, a single cross-compiled Rust binary needs only a few megabytes of RAM and zero external runtime dependencies, backs up easily via `rsync` on plain JSONL and CSV files, splits `telemetry.dht22` and `telemetry.bmp280` with `[csv_mirrors]`, and limits microSD wear. Optional SSE, webhook, and MQTT listeners can still feed Home Assistant or Grafana downstream.

---

## Source Repositories and References

- Firmware, pinouts, circuit diagrams, 3D prints, and maintenance guides: [`https://github.com/viruchith/HomeIOTScripts`](https://github.com/viruchith/HomeIOTScripts)
  - Dual-core WROOM firmware (`v1.4.1`): [`ESP32WROOMInternetTemperatureDoorMonitor.ino`](https://github.com/viruchith/HomeIOTScripts/blob/main/ESP32Scripts/ESP32WROOMInternetTemperatureDoorMonitor.ino) and [maintenance guide](https://github.com/viruchith/HomeIOTScripts/blob/main/ESP32Scripts/esp32-wroom-temperature-door-monitor-maintenance-guide.md)
  - Single-core C3 Super Mini firmware (`v1.3.4`): [`ESP32C3MiniInternetTemperatureMonitor.ino`](https://github.com/viruchith/HomeIOTScripts/blob/main/ESP32Scripts/ESP32C3MiniInternetTemperatureMonitor.ino) and [maintenance guide](https://github.com/viruchith/HomeIOTScripts/blob/main/ESP32Scripts/esp32-c3-mini-temperature-monitor-maintenance-guide.md)
  - 3D-printable STL enclosures: [`3dprints/`](https://github.com/viruchith/HomeIOTScripts/tree/main/3dprints)
  - General hardware notes: [`ESP32 and Raspberry Pi Home Sensors and Modules Reference Guide.md`](https://github.com/viruchith/HomeIOTScripts/blob/main/ESP32%20and%20Raspberry%20Pi%20Home%20Sensors%20and%20Modules%20Reference%20Guide.md)
- Lightweight Rust event ingestion daemon (`v0.4.0`): [`https://github.com/viruchith/EveLog`](https://github.com/viruchith/EveLog)
  - Architecture and line-by-line citations: [`TECHNICAL.md`](https://github.com/viruchith/EveLog/blob/main/TECHNICAL.md)
  - SSE, HMAC-SHA256 webhooks, and MQTT setup: [`LISTENERS.md`](https://github.com/viruchith/EveLog/blob/main/LISTENERS.md)
  - Hardened `systemd` unit and ARMv7 cross-compile script: [`deploy/evelog.service`](https://github.com/viruchith/EveLog/blob/main/deploy/evelog.service) and [`deploy/cross-compile.sh`](https://github.com/viruchith/EveLog/blob/main/deploy/cross-compile.sh)
