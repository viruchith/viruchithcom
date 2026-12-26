---
title: "From Raspberry Pi 2B to Dual-Core ESP32, Rust EveLog, and a Single-Core C3 Super Mini: A Homelab Engineering Log"
description: "How a Raspberry Pi 2 Model B running DietPi, MiniDLNA, and Transmission evolved into a dual-core ESP32-WROOM-32, a lightweight Rust event ingestion daemon (EveLog), and a soldered single-core ESP32-C3 Super Mini. Covers FreeRTOS mutexes, semaphores, open-drain DHT22 drivers, watchdogs, brownouts, and short-circuit lessons."
publishDate: 2026-12-26
category: "Hardware"
tags:
  - "Homelab"
  - "Raspberry Pi"
  - "DietPi"
  - "ESP32"
  - "ESP32-C3"
  - "FreeRTOS"
  - "Rust"
  - "Embedded Systems"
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
> - Pulled out an old Raspberry Pi 2 Model B, installed DietPi, and ran MiniDLNA (UPnP movie streaming), Transmission (headless downloads), miniserve (Rust HTTP file server), MicroBin (pasteboard), AriaNg, and DietPi-Dashboard. Together, all of those services stay under 100 MB of the Pi's 1 GB RAM.
> - Added a DHT22 sensor, 7-segment display, active buzzer, and magnetic reed switch to the Pi's GPIO with a Python script that monitored local ISP outages, showed status, and handled arm/disarm door alarms.
> - Moved the real-time I/O to a dual-core ESP32-WROOM-32 (38-pin) in C++ on FreeRTOS across Core 0 (Wi-Fi, HTTP, watchdog) and Core 1 (door, buzzer, sensor, display), using mutexes, queues, watchdogs, and fixed-size buffers.
> - Wrote [EveLog](https://github.com/viruchith/EveLog) in Rust: a single-binary, RAMlog-safe HTTP event ingestion daemon (Axum and Tokio) cross-compiled for ARMv7 DietPi that accepts Bearer-authenticated JSON events, writes daily rotating JSONL and CSV logs through a single-writer actor, and optionally fans out to SSE, HMAC-SHA256 webhooks, and MQTT.
> - Built a bedroom monitor on a single-core ESP32-C3 Super Mini. Learned to solder its header pins, shorted Board #1 with exposed wires on the first test, fixed brownout reboots and DHT22 faults on Board #2 by replacing wires and the power supply, and wrote hardened Core-0 firmware with a custom open-drain DHT22 driver, dual-priority queues, 9-clock I2C bus recovery, and an anti-burn-in OLED UI.
> - Source code and schematics:
>   - ESP32 firmware, pinouts, guides, and SVGs: [`viruchith/HomeIOTScripts`](https://github.com/viruchith/HomeIOTScripts)
>   - Rust event ingestion daemon (`evelog` v0.4.0): [`viruchith/EveLog`](https://github.com/viruchith/EveLog)

---

## How a Spare Pi Turned Into a Multi-Node Homelab

I pulled an old **Raspberry Pi 2 Model B** out of a drawer, flashed **DietPi**, and turned it into a quiet utility box for UPnP movie streaming and overnight downloads. My unreliable local ISP turned that simple server into a monitoring project. First came a Python script wired to a DHT22 sensor, a 7-segment display, and a buzzer to alert me when the internet dropped. Next came a magnetic reed switch on the door, followed by a dual-core **ESP32-WROOM-32** that dragged me down the embedded C++ and FreeRTOS rabbit hole. Once I needed a proper place for the ESP32 to store events without wearing out flash or overloading the Pi, I wrote a **Rust** daemon. Finally, I added a tiny **ESP32-C3 Super Mini** for the bedroom, which forced me to learn soldering and taught me firsthand about exposed jumper wires and weak USB power supplies.

Below is the technical log of how those pieces fit together, covering architecture changes, FreeRTOS synchronization, hardware faults, power fixes, and the code in both repositories.

```mermaid
flowchart LR
    P1["Phase 1: Pi 2B Utility Box (<100 MB RAM)<br/>DietPi + MiniDLNA + Transmission<br/>miniserve + MicroBin + AriaNg + Dashboard"] --> P2["Phase 2: Pi 2B GPIO Monolith<br/>Python + DHT22 + 7-Seg + Buzzer + Reed"]
    P2 --> P3["Phase 3: Dual-Core ESP32-WROOM-32<br/>FreeRTOS C++ | Core 0 + Core 1<br/>esp32-hall-01"]
    P3 --> P4["Phase 4: Rust EveLog Daemon<br/>ARMv7 Axum + Tokio on DietPi<br/>JSONL / CSV / SSE / Webhooks / MQTT"]
    P4 --> P5["Phase 5: Single-Core ESP32-C3 Super Mini<br/>Soldered + OLED + RGB + Open-Drain DHT22<br/>esp32-c3-bed-01"]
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

## Phase 3: Moving Everything to a Dual-Core ESP32-WROOM-32 (38-Pin)

Wiring a **38-pin ESP32-WROOM-32 DevKit** onto a breadboard changed the whole project. I got a dual-core 32-bit Xtensa LX6 MCU, built-in 2.4 GHz Wi-Fi, hardware timers, NVS (Non-Volatile Storage) flash, and **FreeRTOS** built into the ESP-IDF and Arduino-ESP32 runtime, all drawing a fraction of a watt.

I migrated every sensor, display, alarm, and network check off the Pi onto the ESP32-WROOM-32 (`esp32-hall-01` in the sketch, `esp32-door-01` in the guide template). The 1,331-line C++ firmware (v1.2) is in [`ESP32WROOMInternetTemperatureDoorMonitor.ino`](https://github.com/viruchith/HomeIOTScripts/blob/main/ESP32Scripts/ESP32WROOMInternetTemperatureDoorMonitor.ino), alongside its [maintenance guide](https://github.com/viruchith/HomeIOTScripts/blob/main/ESP32Scripts/esp32-wroom-temperature-door-monitor-maintenance-guide.md) and [hardware reference guide](https://github.com/viruchith/HomeIOTScripts/blob/main/ESP32%20and%20Raspberry%20Pi%20Home%20Sensors%20and%20Modules%20Reference%20Guide.md).

### Hardware Pin Mapping and Wiring Diagram

| Component | Component Pin | ESP32-WROOM-32 GPIO | Engineering Notes |
| --- | --- | --- | --- |
| **TM1637 4-Digit Display** | `CLK` / `DIO` | **GPIO 22** / **GPIO 21** | Bit-banged serial driver with per-device mutex |
| **3.3V Active Buzzer** (2-pin) | `+` / `-` | **GPIO 25** / **GND** | Digital HIGH/LOW via shared priority arbitrator |
| **DHT22 Sensor** | `DATA` | **GPIO 4** | 4.7 kΩ to 10 kΩ pull-up to `3V3` if using bare 4-pin module |
| **Magnetic Door Sensor** | Wire 1 / Wire 2 | **GPIO 32** / **GND** | `INPUT_PULLUP` (`LOW` = `CLOSED`, `HIGH` = `OPEN`) |
| **Power Rail** | `VCC` / `GND` | `3V3` / `GND` | Use a dedicated **5V / 1A to 2A** wall adapter (not an unpowered hub) |

![ESP32-WROOM-32 38-Pin Door, Temperature, and Internet Monitor Circuit Diagram](../../assets/blog/esp32-wroom-temperature-door-monitor-circuit.svg)

*Source schematic: [`esp32-wroom-temperature-door-monitor-circuit.svg`](https://github.com/viruchith/HomeIOTScripts/blob/main/ESP32Scripts/esp32-wroom-temperature-door-monitor-circuit.svg) in `HomeIOTScripts`.*

### Dual-Core FreeRTOS Task Architecture

Coming from backend software, explicit core affinity is one of the most useful things about the ESP32-WROOM-32. Espressif's Wi-Fi and lwIP TCP/IP stack run primarily on **Core 0**, leaving **Core 1** free for physical I/O. In `createTasks()` ([lines 1244-1253](https://github.com/viruchith/HomeIOTScripts/blob/main/ESP32Scripts/ESP32WROOMInternetTemperatureDoorMonitor.ino#L1244-L1253)), I split all seven tasks across both cores and left Arduino's `loop()` idling with `vTaskDelay(pdMS_TO_TICKS(1000))`:

```mermaid
flowchart TD
    subgraph Core1["Core 1 — Real-Time Hardware I/O"]
        Door["doorTask (Prio 3 | 4096 B)<br/>50ms debounce | reed switch"]
        Buz["buzzerTask (Prio 3 | 4096 B)<br/>Priority arbitrator | 180s cap"]
        Sens["sensorTask (Prio 1 | 5120 B)<br/>DHT22 @ 2.5s | 5-sample median"]
        Disp["displayTask (Prio 1 | 4096 B)<br/>TM1637 IST clock / temp / Lost / conn"]
    end

    subgraph Sync["Synchronization & Persistence"]
        StateMux["g_state_mux (Mutex)<br/>SystemState g_state"]
        DispMux["TM1637Driver::_mux (Mutex)<br/>Protects CLK/DIO bit-banging"]
        LogMux["g_log_mux (Mutex)<br/>Serialized IST Serial logs"]
        EvtQ["g_event_queue (32 x 256 B)<br/>xQueuePeek before Pop"]
        ChirpQ["g_chirp_queue (8 items)<br/>Decoupled buzzer chirps"]
        NVS["NVS Flash (Preferences)<br/>Persists armed flag"]
    end

    subgraph Core0["Core 0 — Networking, Telemetry & Control"]
        NetWdt["netWatchdogTask (Prio 2 | 8192 B)<br/>TCP probes + Wi-Fi backoff + NTP"]
        Telem["telemetryTask (Prio 1 | 8192 B)<br/>HTTP POST + Bearer + retries"]
        Ctrl["controlTask (Prio 1 | 6144 B)<br/>HTTP API (:80) + Serial CLI (115200)"]
    end

    Door --> StateMux
    Door --> ChirpQ
    Door --> EvtQ
    ChirpQ --> Buz
    StateMux --> Buz
    Sens --> StateMux
    Sens --> EvtQ
    StateMux --> Disp
    Disp --> DispMux
    NetWdt --> StateMux
    NetWdt --> EvtQ
    EvtQ --> Telem
    Ctrl --> StateMux
    Ctrl --> NVS
    Ctrl --> EvtQ
    Telem -->|"POST /events<br/>(Bearer Token)"| Pi["Raspberry Pi 2B<br/>EveLog (Rust)"]
```

| Task | Core | Priority | Stack (Bytes) | Role |
| --- | :---: | :---: | :---: | --- |
| `doorTask` | **1** | **3** | `4096` | Debounces magnetic reed switch (`50 ms`), triggers immediate breach state if armed and open. |
| `buzzerTask` | **1** | **3** | `4096` | Owns `GPIO 25` exclusively; arbitrates alarms over outage beeps over normal chirps. |
| `sensorTask` | **1** | `1` | `5120` | Polls DHT22 every `2.5 s`, applies 5-sample median filter, emits `env.reading` every `60 s` or `sensor.fault` after `6` consecutive failures. |
| `displayTask` | **1** | `1` | `4096` | Alternates `3 s` 12-hour IST clock (blinking colon) and `3 s` rounded temperature (`--°C` on fault); overrides with `Lost`/`conn` during ISP events. |
| `netWatchdogTask` | **0** | **2** | `8192` | Probes 5 fallback DNS/HTTPS targets (`1.1.1.1:53`, `8.8.8.8:53`, `9.9.9.9:53`, `208.67.222.222:53`, `1.1.1.1:443`) with a `5 s` grace period before confirming an outage. |
| `telemetryTask` | **0** | `1` | `8192` | Drains `g_event_queue` via `xQueuePeek` → HTTP `POST` with Bearer token → `xQueueReceive` on `2xx`. |
| `controlTask` | **0** | `1` | `6144` | Serves `/health`, `/status`, and Bearer-protected `/arm`, `/disarm`, `/silence`, `/reboot`, plus the `115200` baud Serial CLI. |

### Mutexes, Semaphores, and Hardening in Dual-Core C++

In backend services, slow memory leaks can hide for hours and threads rarely touch the same physical wire. On an ESP32 with roughly 300 KB of usable heap and hardware registers shared between two cores, a missing or sloppy lock turns directly into a garbled display frame, a random beep, or a Guru Meditation panic.

Five patterns stabilized the WROOM firmware:

1. **FreeRTOS mutexes (`xSemaphoreCreateMutex`) with priority inheritance.** Unlike a plain binary semaphore, a FreeRTOS mutex raises the lock holder's priority to match the highest-priority waiting task. That matters when a Priority-1 `displayTask` or `sensorTask` briefly holds `g_state_mux` while Priority-3 `doorTask` or `buzzerTask` needs it. I used three separate mutexes: `g_state_mux` guards `SystemState` (tasks copy it to a stack local and release the lock before slow I/O), `g_log_mux` stops Core 0 and Core 1 from interleaving UART serial lines, and `TM1637Driver::_mux` serializes bit-banged CLK/DIO writes so segment shift registers cannot tear mid-byte.

2. **A single owner for the buzzer, fed by a queue.** Letting `doorTask`, `controlTask`, and `netWatchdogTask` call `digitalWrite(BUZZER_PIN, ...)` directly makes them fight over the pin. Instead, only `buzzerTask` writes to `GPIO 25`. Routine feedback arrives through `g_chirp_queue` (`8` slots), and the loop enforces strict priority: armed breach alarm (capped at `180 s` so a forgotten alarm shuts off) beats synced network outage/restore beeps, which beat door and CLI chirps.

3. **Peek-before-pop event delivery (`xQueuePeek`).** Calling `xQueueReceive()` before sending an HTTP POST silently loses `system.boot` or `door.breach` whenever the router or logger restarts. `telemetryTask` peeks at the head of `g_event_queue` (`32 × 256 B`), posts with `1500 ms` connect and `2000 ms` read timeouts, and pops the item only after HTTP `2xx` (or after `5` failed attempts, incrementing `dropped_events`).

4. **Fixed `char[]` buffers instead of Arduino `String`.** Constantly allocating and freeing small `String` objects fragments the heap over long uptimes until an HTTP allocation fails. Every log line (`char line[256]`), queued payload (`struct EventItem { char json[256]; }`), and auth header (`char auth_header[160]`) uses fixed storage with `snprintf` and `vsnprintf`.

5. **Watchdog, radio trimming, NVS, and reset diagnostics.** All seven tasks register with `esp_task_wdt` (`30 s` timeout, `trigger_panic = true`) and reset it every loop iteration so any hang forces a reboot. Calling `btStop()` at boot disables Bluetooth to free RAM and save about 15 to 20 mA. NVS `Preferences` stores the `armed` flag across power cuts and resets; if the board wakes up armed with the door open, `doorTask` immediately logs `door.breach` (`{"source":"startup"}`). I also record `esp_reset_reason()` in `system.boot`. That paid off when the TM1637 display froze on temperature while the buzzer went silent until pressing `RST` (the TM1637 retains its last frame in internal RAM, masking a Core 1 stall). Checking the reset reason code distinguishes normal power-on (`1`), software reboot (`3`), Guru Meditation panic (`4`), Task Watchdog (`6`), and brownout (`9`).

---

## Phase 4: EveLog, a Lightweight Rust Event Ingestion Daemon

Once the ESP32-WROOM-32 ran on its own, it needed somewhere durable to send events. Writing continuously to ESP32 flash wears it out and ties history to the board. Running InfluxDB, Telegraf, and Grafana on a 1 GB RAM Raspberry Pi 2B already hosting MiniDLNA, Transmission, miniserve, MicroBin, AriaNg, and DietPi-Dashboard (under 100 MB combined) would wipe out the whole point of keeping the box lean, all for a handful of door events and one telemetry reading per minute. A quick Flask app would also need careful handling for concurrent requests, log rotation, DietPi's RAMlog, and SD-card stalls.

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

Line-by-line citations are in [`TECHNICAL.md`](https://github.com/viruchith/EveLog/blob/main/TECHNICAL.md). The main pieces map directly to Pi 2B and ESP32 constraints:

- Storage validation ([`src/config.rs`](https://github.com/viruchith/EveLog/blob/main/src/config.rs)): `log_dir` defaults to `/home/dietpi/evelog/logs` on persistent `ext4` rather than `/var/log` or `/tmp`. On startup, EveLog runs `create_dir_all` and writes and deletes `.evelog-write-probe-<pid>` before binding the TCP listener, so broken paths fail immediately.
- Non-blocking backpressure ([`src/api.rs`](https://github.com/viruchith/EveLog/blob/main/src/api.rs)): `ingest_event` calls `state.tx.try_send(stored)` instead of `.send().await`. When the microSD card stalls or traffic spikes, Tokio workers keep moving, memory stays capped at `queue_capacity * size_of::<StoredEvent>()`, and clients receive `503 Service Unavailable` so the ESP32 retries later.
- Single-writer persistence ([`src/writer.rs`](https://github.com/viruchith/EveLog/blob/main/src/writer.rs)): Only `WriterActor` holds open file handles for `events_YYYY-MM-DD.jsonl`, `telemetry_YYYY-MM-DD.csv`, and custom `[csv_mirrors]` (`telemetry_<slug>_YYYY-MM-DD.csv`). Every write flushes right away, I/O errors clear cached handles so the next event reopens them, and `SIGINT`/`SIGTERM` drops the `mpsc::Sender` so `WriterActor` drains remaining queued events before exiting.
- Filename-based retention ([`src/retention.rs`](https://github.com/viruchith/EveLog/blob/main/src/retention.rs)): Pruning checks strict 10-byte ASCII `YYYY-MM-DD` dates in known filenames rather than `mtime`, which shifts during backups and copies. Cutoff math is overflow-safe (default `35` days) and ignores unrelated files and subdirectories.
- Authentication and redaction ([`src/auth.rs`](https://github.com/viruchith/EveLog/blob/main/src/auth.rs)): Middleware requires an exact `"Bearer "` prefix, checks every configured token with `subtle::ConstantTimeEq` without early exit, and runs outside `DefaultBodyLimit` so unauthenticated callers get `401` before the body is read. Named tokens under `[auth_tokens]` are unbound to the payload's `device` field, letting me revoke or rotate `esp32-c3-bed-01` without touching `esp32-hall-01`. Custom `Debug` impls on `ClientToken` and `Config` always print `"<redacted>"`.
- Systemd isolation ([`deploy/evelog.service`](https://github.com/viruchith/EveLog/blob/main/deploy/evelog.service)): Runs unprivileged as `dietpi` with restricted filesystem access:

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

- Optional fan-out ([`LISTENERS.md`](https://github.com/viruchith/EveLog/blob/main/LISTENERS.md)): All three downstream listeners are off by default in v0.4.0 and only fire after an event enters the writer queue. EveLog can stream SSE at `GET /events/stream` (supporting `?device=`, `?type=`, `?type_prefix=`, and `?min_severity=`, subscriber caps, and `event: lagged` notices), deliver HTTP webhooks signed with HMAC-SHA256 (`X-EveLog-Signature-256: sha256=<hex>`) with optional Bearer auth and exponential backoff, and publish MQTT messages over `rumqttc` with pure-Rust `rustls` TLS and topic sanitization (stripping or blocking `/`, `+`, `#`, whitespace, and control characters).

A typical telemetry payload sent from either ESP32 looks like this:

```json
{
  "device": "esp32-c3-bed-01",
  "type": "telemetry.env",
  "severity": "info",
  "data": { "temp_c": 24, "humidity_pct": 55.2, "rssi": -58 }
}
```

EveLog stamps server-side `received_at_utc` and `received_at_local` RFC 3339 timestamps on receipt, which keeps timelines accurate even if a freshly booted board has not synced NTP yet.

---

## Phase 5: ESP32-C3 Super Mini: Soldering, Short Circuits, Brownouts, and Single-Core Firmware

After the hall monitor stabilized on the WROOM-32, I built a compact internet and temperature monitor for my bedroom (`esp32-c3-bed-01`) using an **ESP32-C3 Super Mini**: a thumb-sized USB-C board running a **single-core 32-bit RISC-V (RV32IMC) CPU**.

### Soldering, One Dead Board, and Power Issues

Unlike the breadboard-ready 38-pin WROOM DevKit, the ESP32-C3 Super Mini arrived with unsoldered header pins. I had to learn basic soldering: setting iron temperature, tinning the tip, heating pad and pin together, checking for clean joints, and catching solder bridges.

On the first test run, exposed wires touched and shorted Board #1 dead. From then on, I insulated exposed joints, kept loose jumper bundles off conductive surfaces, checked `3V3`-to-`GND` continuity before plugging in USB, and left strapping pins (`GPIO 2`, `GPIO 8`, `GPIO 9`) unconnected.

Board #2 booted after careful soldering, then ran into frequent reboots and repeated DHT22 sensor faults. Narrowing it down took separating wiring and power issues from code issues. I replaced the suspect jumper wires (loose contact resistance breaks open-drain DHT22 reads and drops voltage), switched to a clean, dedicated USB power adapter so Wi-Fi TX spikes stopped browning out the small onboard LDO regulator, lowered transmit power in firmware to `WIFI_POWER_8_5dBm` to reduce peak current and heat, and rewrote the firmware for single-core scheduling (`1,783` lines in [`ESP32C3MiniInternetTemperatureMonitor.ino`](https://github.com/viruchith/HomeIOTScripts/blob/main/ESP32Scripts/ESP32C3MiniInternetTemperatureMonitor.ino), documented in [`esp32-c3-mini-temperature-monitor-maintenance-guide.md`](https://github.com/viruchith/HomeIOTScripts/blob/main/ESP32Scripts/esp32-c3-mini-temperature-monitor-maintenance-guide.md)).

### Bedroom Monitor Pinout and Wiring Diagram

| Peripheral | Interface | ESP32-C3 Pin(s) | Notes |
| --- | --- | --- | --- |
| **0.96" SSD1306 OLED** (128×64, Blue) | I²C (`400 kHz`, `0x3C`) | `SDA = GPIO 3`, `SCL = GPIO 4` | Non-strapping pins; hardware `Wire.setTimeOut(50)` |
| **DHT22** (3-pin) | Open-drain 1-wire | `DAT = GPIO 5` | `GPIO_MODE_INPUT_OUTPUT_OD` + internal pull-up |
| **4-pin RGB LED** | PWM (`analogWrite`) | `R = GPIO 6`, `G = GPIO 7`, `B = GPIO 10` | Solid green online / 400 ms blinking red offline |
| **Strapping pins** | Unconnected | `GPIO 2`, `GPIO 8`, `GPIO 9` | Left floating for safe boot and USB flashing |

![ESP32-C3 Super Mini Bedroom Environment Monitor Wiring Diagram](../../assets/blog/esp32-c3-mini-temperature-monitor-circuit.svg)

*Source schematic: [`esp32-c3-mini-temperature-monitor-circuit.svg`](https://github.com/viruchith/HomeIOTScripts/blob/main/ESP32Scripts/esp32-c3-mini-temperature-monitor-circuit.svg) in `HomeIOTScripts`.*

### Running FreeRTOS on a Single Core

On the dual-core WROOM-32, Wi-Fi and lwIP stay on Core 0 while sensors and the display run on Core 1. On the ESP32-C3, everything shares **Core 0**: the FreeRTOS kernel, Wi-Fi/lwIP, USB-Serial-JTAG CDC, timers, ISRs, I²C OLED updates, HTTP POSTs, and microsecond DHT22 timing. BedNetMon relies heavily on semaphores, mutexes, queues, and tight critical sections to keep those tasks from starving each other:

```mermaid
flowchart TD
    subgraph Prio2["Priority 2 Tasks (Core 0 — Supervision & Timing)"]
        S["sensorTask<br/>4096 B | 2.5s cadence"]
        L["ledTask<br/>3072 B | 40ms cadence"]
        N["netWatchdogTask<br/>8192 B | 5s / 0.5s"]
    end

    subgraph Sync["Synchronization & IPC Primitives (Core 0)"]
        SM["g_state_mux (Mutex)<br/>Priority Inheritance"]
        LM["g_log_mux (Mutex)<br/>USB CDC Serial"]
        DM["g_dht_mux (portMUX)<br/>Short IRQ Mask (< 4.5ms)"]
        AQ["g_alert_queue<br/>16 x 256 B (High Priority)"]
        TQ["g_telem_queue<br/>32 x 256 B (Low Priority)"]
        WDT["ESP Task WDT<br/>30s | idle_core_mask = 0"]
    end

    subgraph Prio1["Priority 1 Tasks (Core 0 — Bulk I/O & UI)"]
        D["displayTask<br/>5120 B | 4 fps OLED"]
        T["telemetryTask<br/>8192 B | Dual-Queue HTTP"]
        C["controlTask<br/>6144 B | HTTP + Serial CLI"]
    end

    S --> DM
    S --> SM
    S -->|"telemetry.env"| TQ
    S -->|"sensor.fault / recovered"| AQ
    N --> SM
    N -->|"wifi / net alerts"| AQ
    L --> SM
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

#### 1. Custom Open-Drain DHT22 Driver (`readDht22Safe`)

Stock DHT libraries often mask interrupts for 10 to 80 ms on reads or timeouts, which can stall Wi-Fi and FreeRTOS ticks on a single-core ESP32-C3. My open-drain driver ([lines 299-389](https://github.com/viruchith/HomeIOTScripts/blob/main/ESP32Scripts/ESP32C3MiniInternetTemperatureMonitor.ino#L299-L389)) limits the critical section to the handshake and 40-bit capture, and returns a specific `DhtErr` enum code (`STUCK_LOW`, `RISE_TO`, `NO_ACK_L`, `ACK_L_TO`, `ACK_H_TO`, `BIT_L_TO`, `BIT_H_TO`, `CHECKSUM`, `RANGE`):

```cpp
// 1. Non-blocking stuck-LOW check with interrupts ON
bool idle_high = false;
for (int i = 0; i < 20; ++i) {
    if (gpio_get_level(pin) == 1) { idle_high = true; break; }
    vTaskDelay(pdMS_TO_TICKS(1));
}
if (!idle_high) return DHT_ERR_STUCK_LOW;

// 2. Host start pulse (~1.2 ms LOW) with interrupts still ON
gpio_set_level(pin, 0);
delayMicroseconds(1200);

// 3. Tight critical section: fails in < 1.5 ms, completes in ~4.5 ms
portENTER_CRITICAL(&g_dht_mux);
gpio_set_level(pin, 1); // Release open-drain line to pull-up
// ... strict microsecond waits (60us rise, 120us ACK, 100/120us bit timeouts) ...
// DHT22: ~26-28us = 0, ~70us = 1 (threshold: > 48us)
portEXIT_CRITICAL(&g_dht_mux);
```

Because `sensorTask` includes the `DhtErr` string in `/status` and `sensor.fault` events sent to EveLog, I can tell a wiring failure (`NO_ACK_L` or `STUCK_LOW`) apart from electrical noise (`CHECKSUM`).

#### 2. Task Watchdog With `idle_core_mask = 0`

On ESP-IDF 5.0 and newer, leaving Core 0's idle task inside the Task Watchdog mask triggers false panics whenever Wi-Fi management, SSD1306 frame pushes, and HTTP handshakes briefly saturate the core. Setting `idle_core_mask = 0` while registering all six worker tasks directly catches real hangs without false resets ([lines 435-460](https://github.com/viruchith/HomeIOTScripts/blob/main/ESP32Scripts/ESP32C3MiniInternetTemperatureMonitor.ino#L435-L460)):

```cpp
esp_task_wdt_config_t wdt_cfg = {
    .timeout_ms     = WDT_TIMEOUT_SEC * 1000U, // 30s
    .idle_core_mask = 0,                       // Don't panic on transient Core 0 bursts
    .trigger_panic  = true,
};
```

Long delays go through `delayWithWdt()`, which breaks waits into slices of 500 ms or less, resets the watchdog each slice, and exits early if Wi-Fi drops.

#### 3. Lock Ordering, Copy-Under-Lock, and Single-Owner Wi-Fi

With six tasks sharing Core 0 across two priority tiers (Priority 2: `sensor`, `led`, `net_wdt`; Priority 1: `display`, `telemetry`, `control`), the locking rules stay strict:

- `g_state_mux` and `g_log_mux` are FreeRTOS mutexes with priority inheritance and bounded timeouts (20 to 200 ms on `g_state_mux`). Tasks snapshot state into local variables and release `g_state_mux` before I²C rendering, `snprintf`, or HTTP POSTs.
- `emitEvent()` is never called while holding `g_state_mux`, because a full queue causes `emitEvent()` to acquire `g_state_mux` to increment `dropped_events`.
- `WiFi.setAutoReconnect(false)` and `WiFi.persistent(false)` make `netWatchdogTask` the sole Wi-Fi owner. Before reconnecting, it sets `g_state.net_reconfiguring = true`, waits `50 ms` so `telemetryTask` stops opening new sockets, disconnects, settles for `150 ms`, reconnects, waits `WIFI_POST_SETTLE_MS = 500`, and increments `wifi_connect_epoch` so `sensorTask` queues a fresh reading right away.

#### 4. Dual-Queue Priority Streaming

A single queue works until a half-hour outage lets periodic `telemetry.env` readings crowd out `net.lost` or `sensor.fault` alerts. On the C3, I split delivery into two queues: `g_alert_queue` (`16 × 256 B`) for `system.boot`, `system.reboot`, `wifi.connected`, `net.lost`, `net.restored`, `sensor.fault`, and `sensor.recovered`, and `g_telem_queue` (`32 × 256 B`) for periodic `telemetry.env` payloads.

`telemetryTask` always peeks `g_alert_queue` first and reads `g_telem_queue` only when no alerts are pending. HTTP `2xx` pops the item; permanent `4xx` errors (excluding `408` and `429`) pop it and increment `dropped_events`; transient failures (`5xx`, `408`, `429`, timeouts) keep it at the head of the queue with exponential backoff (`1, 2, 4, 8, 15 s`). Manual `/reboot` uses a deferred window (500 to 2000 ms) so `system.reboot` flushes to EveLog before `ESP.restart()` executes.

#### 5. I²C 9-Clock Recovery, OLED Anti-Burn-In, and Stack Diagnostics

Noisy jumper wires can wedge an I²C bus mid-byte with SDA held LOW, and static numbers burn into SSD1306 panels left on 24/7. On boot or after two consecutive 15 s ACK failures, `displayTask` bit-bangs up to 9 SCL pulses while polling SDA until HIGH, issues a STOP condition, and re-initializes I²C at `400 kHz` with `Wire.setTimeOut(50)`. To reduce burn-in, the UI runs a 12-point pixel orbit (`dx ∈ [-2..2], dy ∈ [-1..1]`) every `60 s`, swaps rows with a checkerboard curtain wipe every `5 min` (plus a daytime-only invert flash), and drops SSD1306 contrast from `0x60` to `0x18` between `22:00` and `06:30 IST` once NTP syncs.

`GET /status` and Serial `diag` return `uxTaskGetStackHighWaterMark()` in bytes for all six tasks alongside `free_heap`, `min_free_heap`, `dht_err`, `oled_ok`, and queue depths, so stack headroom stays visible.

```mermaid
stateDiagram-v2
    [*] --> BootProbing: Task Start (ever_online = false)
    BootProbing --> BootProbing: Probe fail (500ms, RGB blinking RED)
    BootProbing --> Online: TCP:53 OK (emit net.restored if uptime >= 30s)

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

## Three Generations Compared

| Dimension | Pi 2B (Python Monolith) | ESP32-WROOM-32 (38-Pin) | ESP32-C3 Super Mini |
| --- | --- | --- | --- |
| **Role Today** | Runs **DietPi**, MiniDLNA, Transmission, miniserve, MicroBin, AriaNg, DietPi-Dashboard & **EveLog (Rust)** | Hall Door, Temp & Internet Monitor (`esp32-hall-01`) | Bedroom Temp & Internet Monitor (`esp32-c3-bed-01`) |
| **CPU / Cores** | Quad-core ARMv7 (Linux) | Dual-core Xtensa LX6 (Core 0 + Core 1) | Single-core RISC-V RV32IMC (Core 0 only) |
| **Firmware / Runtime** | Python on Linux | C++ / FreeRTOS (`1,331` lines) | C++ / FreeRTOS (`1,783` lines) |
| **DHT22 Driver** | User-space library | Adafruit `DHT` + 5-sample median | Custom open-drain (`< 4.5 ms` critical section) + 10-state `DhtErr` + 5-sample median |
| **Local Display / Alert** | 7-seg + active buzzer | TM1637 4-digit + active buzzer (3-tier arbitrator) | 0.96" SSD1306 I²C OLED (anti-burn-in UI) + PWM RGB LED |
| **Event Queueing** | Local / ad-hoc | Single queue (`32 × 256 B`), `xQueuePeek` | Dual priority queues: Alert (`16`) > Telemetry (`32`) |
| **Watchdog Strategy** | OS / systemd | `esp_task_wdt` (`30 s`, 7 tasks) | `esp_task_wdt` (`30 s`, `idle_core_mask = 0`, 6 tasks) |
| **Wi-Fi Ownership** | Linux NetworkManager / DietPi | `WiFi.setAutoReconnect(true)` + backoff | Sole owner (`netWatchdogTask`) + `net_reconfiguring` handshake + `8.5 dBm` TX |
| **Biggest Lesson** | Don't tie real-time GPIO to a media/torrent OS | Copy-under-lock, fixed buffers & `esp_reset_reason()` | Soldering safety, power quality & strict single-core concurrency |

---

## Practical Checklist for Hobbyists and Homelabbers

### Hardware and Power
1. Check `3V3`-to-`GND` continuity with a multimeter after soldering any board like the ESP32-C3 Super Mini, before applying USB power. A multimeter costs less than replacing a shorted board.
2. Suspect power and wires before blaming code. Frequent ESP32 reboots and `DHT_ERR_NO_ACK_L` errors usually come from weak USB hubs, thin cables, loose dupont jumpers, or missing pull-up resistors. Check `esp_reset_reason()` (`9` indicates a brownout).
3. Leave ESP32-C3 strapping pins (`GPIO 2`, `GPIO 8`, `GPIO 9`) unconnected to avoid boot loops and failed flashes.
4. Unplug USB power before moving jumpers on `3V3`, `GND`, or GPIO.

### Embedded Firmware (ESP32 and FreeRTOS)
5. Use `xSemaphoreCreateMutex()` for priority inheritance, copy shared state into local stack variables, and release the lock before I²C calls, serial formatting, or HTTP requests.
6. On single-core MCUs like the ESP32-C3, keep interrupt-masked critical sections short so Wi-Fi and FreeRTOS ticks keep running. Check idle line state and send start pulses with interrupts enabled.
7. Pair `xQueuePeek()` with HTTP status classification (`2xx` pops, transient errors retry with backoff) so brief router drops do not wipe out alerts.
8. Call `btStop()` if Bluetooth is unused, keep hot loops free of dynamic `String` allocations, and report `uxTaskGetStackHighWaterMark()` from your status endpoint.

### Edge Backend (Raspberry Pi and DietPi)
9. Do not write persistent IoT logs under `/var/log` or `/tmp` on DietPi. Run `df -Th <log_dir>` to confirm it sits on `ext4` rather than `tmpfs`.
10. Separate HTTP ingestion from disk I/O with a bounded `mpsc` channel, `try_send`, and a single-writer actor so microSD stalls return `503` backpressure instead of stalling workers.

---

## FAQ

**Why move from Python on a Raspberry Pi 2B to an ESP32 instead of refining the script under `systemd`?**
An ESP32 gives deterministic microsecond timing under FreeRTOS, uses less than a watt, sits directly next to the hall door or bedroom shelf, and stays online during Pi 2B reboots and upgrades.

**Why does my DHT22 keep returning `NaN` or crashing my ESP32-C3?**
The usual causes are loose jumpers, a missing pull-up resistor, or a noisy 3.3 V rail, along with stock DHT libraries that disable interrupts too long on a single-core RISC-V CPU. Short open-drain reads with tight microsecond timeouts, a 5-sample median filter, and explicit failure codes (`STUCK_LOW`, `NO_ACK_L`, `CHECKSUM`) make the readings reliable and faults easy to diagnose.

**Is a dual-core ESP32-WROOM-32 better than an ESP32-C3 Super Mini?**
When combining Wi-Fi with multiple sensors, displays, or actuators, the dual-core WROOM-32 has more headroom because Core 1 handles hardware while Core 0 handles networking. The C3 Super Mini fits compact, low-cost, single-purpose USB-C nodes once you account for single-core scheduling and power quality.

**Why write EveLog in Rust instead of running InfluxDB and Grafana on the Pi 2B?**
On a 1 GB RAM Pi 2B already running MiniDLNA, Transmission, miniserve, MicroBin, AriaNg, and DietPi-Dashboard under 100 MB of RAM, a single cross-compiled Rust binary needs only a few megabytes of RAM and zero external runtime dependencies, backs up easily via `rsync` on plain JSONL and CSV files, and limits microSD wear. Optional SSE, webhook, and MQTT listeners can still feed Home Assistant or Grafana downstream.

---

## Source Repositories and References

- Firmware, pinouts, circuit diagrams, and maintenance guides: [`https://github.com/viruchith/HomeIOTScripts`](https://github.com/viruchith/HomeIOTScripts)
  - Dual-core WROOM firmware: [`ESP32WROOMInternetTemperatureDoorMonitor.ino`](https://github.com/viruchith/HomeIOTScripts/blob/main/ESP32Scripts/ESP32WROOMInternetTemperatureDoorMonitor.ino)
  - Single-core C3 Super Mini firmware: [`ESP32C3MiniInternetTemperatureMonitor.ino`](https://github.com/viruchith/HomeIOTScripts/blob/main/ESP32Scripts/ESP32C3MiniInternetTemperatureMonitor.ino)
  - General hardware notes: [`ESP32 and Raspberry Pi Home Sensors and Modules Reference Guide.md`](https://github.com/viruchith/HomeIOTScripts/blob/main/ESP32%20and%20Raspberry%20Pi%20Home%20Sensors%20and%20Modules%20Reference%20Guide.md)
- Lightweight Rust event ingestion daemon: [`https://github.com/viruchith/EveLog`](https://github.com/viruchith/EveLog)
  - Architecture and line-by-line citations: [`TECHNICAL.md`](https://github.com/viruchith/EveLog/blob/main/TECHNICAL.md)
  - SSE, HMAC-SHA256 webhooks, and MQTT setup: [`LISTENERS.md`](https://github.com/viruchith/EveLog/blob/main/LISTENERS.md)
  - Hardened `systemd` unit and ARMv7 cross-compile script: [`deploy/evelog.service`](https://github.com/viruchith/EveLog/blob/main/deploy/evelog.service) and [`deploy/cross-compile.sh`](https://github.com/viruchith/EveLog/blob/main/deploy/cross-compile.sh)
