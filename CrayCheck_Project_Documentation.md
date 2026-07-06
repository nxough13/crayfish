# CrayCheck — Full Project Documentation
*For Kiro AI: Complete project context, structure, pin configs, flow, and hardware details*

---

## 1. Project Overview

**CrayCheck** is a smart crayfish aquarium monitoring system built by Group 6, BSIT-S-3A-T, TUP Taguig, under Prof. Nestor Valdez.

The system monitors a crayfish aquarium using 6 sensor-actuator pairs, an AI-powered camera detection pipeline, a web/mobile dashboard, and MongoDB cloud logging. The hardware is split between a **Raspberry Pi 5** (brain, camera, backend server) and an **ESP32-WROOM** (sensor + actuator controller), connected via USB serial.

---

## 2. Hardware Components

### 2.1 Main Controllers
| Device | Role |
|---|---|
| Raspberry Pi 5 (4GB) | Main computer. Runs Python backend (main.py), Node.js web server (main.js), camera AI detection, MongoDB logging |
| ESP32-WROOM DevKit | Sensor + actuator controller. Reads all sensors, controls all relays/drivers. Connected to Pi via USB `/dev/ttyUSB0` |

### 2.2 Sensors
| Sensor | Model | Measures | Interface |
|---|---|---|---|
| Ammonia | MQ-137 | Ammonia gas in air above tank | Analog → GPIO35 |
| Temperature | DS18B20 (waterproof probe) | Water temperature | 1-Wire digital → GPIO15 |
| Turbidity | Submersible probe + red PCB board | Water cloudiness (NTU) | Analog → GPIO34 |
| Water Flow | YF-S201 (inline, NOT submerged) | Water flow rate through filtration tube | Digital pulse (Hall effect) → GPIO27 |
| Camera | Raspberry Pi Camera Module | Crayfish detection, egg detection, motion | CSI ribbon → Pi directly |

### 2.3 Actuators
| Actuator | Power | Control Method | Purpose |
|---|---|---|---|
| UV Sterilizer lamp | 220V AC | 1-ch relay (active LOW) → GPIO4 | Kills bacteria when turbidity is high |
| Submersible Water Pump (main) | 220V AC | 1-ch relay (active LOW) → GPIO26 | Drain/circulate water when ammonia is critical |
| Solenoid Valve | 12V DC | 1-ch relay → GPIO14 | Safety shutoff for filtration loop when flow stops |
| Peltier Cooler TEC1-12706 | 12V DC | BTS7960 H-bridge → RPWM=GPIO16, LPWM=GPIO17 | Cools tank water when temp is too high |
| Peltier Circulation Pump | 12V DC | 1-ch relay (active LOW) → GPIO25 | Circulates water through Peltier cold plate — always follows Peltier ON/OFF |
| NEMA17 Stepper Motor | 12V DC | A4988 driver → STEP=GPIO12, DIR=GPIO2, ENABLE=GPIO13 | Automated fish feeder — rotates to dispense food |

### 2.4 Power Requirements
| Component | Voltage | Notes |
|---|---|---|
| ESP32 | 5V via USB from Pi | GPIO signal pins are 3.3V |
| Relay modules (coil) | 5V from ESP32 VIN | Controls the high-voltage side independently |
| Peltier TEC1-12706 | 12V DC external supply | Up to 6A — needs dedicated 12V PSU |
| Solenoid Valve | 12V DC external supply | ~500mA–1A |
| Peltier Circ. Pump | 12V DC external supply | Shares 12V rail with Peltier |
| NEMA17 + A4988 | 12V DC external supply | 2A |
| UV Sterilizer | 220V AC | Switched via relay |
| Main Water Pump | 220V AC | Switched via relay |

---

## 3. Pin Configuration (ESP32-WROOM)

```
// ================= SENSOR PINS =================
TURBIDITY_PIN       = 34   // Analog input (ADC)
DS18B20_PIN         = 15   // 1-Wire digital (+ 4.7kΩ pull-up to 3.3V)
FLOW_PIN            = 27   // Digital interrupt (INPUT_PULLUP)
MQ137_PIN           = 35   // Analog input (ADC)

// ================= RELAY PINS (active LOW) =================
UV_RELAY_PIN        =  4   // UV Sterilizer (HIGH = OFF, LOW = ON)
SOLENOID_RELAY_PIN  = 14   // Solenoid Valve (HIGH = OFF, LOW = ON)
PUMP_RELAY_PIN      = 26   // Main Water Pump (HIGH = OFF, LOW = ON)
CIRC_PUMP_RELAY_PIN = 25   // Peltier Circulation Pump (HIGH = OFF, LOW = ON)

// ================= BTS7960 H-BRIDGE (Peltier) =================
RPWM = 16
LPWM = 17
R_EN = 18
L_EN = 19

// ================= A4988 STEPPER DRIVER =================
STEP_PIN   = 12
DIR_PIN    =  2
ENABLE_PIN = 13

// ================= MICROSTEPPING (hardwired on A4988) =================
MS1 = 3.3V   // 1/8 microstepping
MS2 = 3.3V
MS3 = GND
// Result: 200 full steps × 8 = 1600 steps = 1 full rotation (360°)
```

### Initial States on Boot
```
UV_RELAY_PIN        → HIGH  (UV OFF)
SOLENOID_RELAY_PIN  → LOW   (Valve CLOSED)
PUMP_RELAY_PIN      → HIGH  (Pump OFF)
CIRC_PUMP_RELAY_PIN → HIGH  (Circ Pump OFF)
RPWM, LPWM          → 0     (Peltier OFF)
ENABLE_PIN          → HIGH  (Stepper disabled)
R_EN, L_EN          → HIGH  (H-bridge enabled)
```

---

## 4. Communication Architecture

### ESP32 ↔ Raspberry Pi
- **Method:** USB Serial (`/dev/ttyUSB0`)
- **Baud rate:** 115200
- **Why USB not UART GPIO:** UART GPIO was attempted first (Pi Pin8→GPIO16, Pin10→GPIO17) but had hardware issues; switched to USB which is stable

### Serial Output Format (ESP32 → Pi, every 1 second)
```
TURBIDITY:2371 | WATER:CLEAR | TEMP:26.50 | FLOW:1.24L/min | TOTAL:0.234L | VALVE:OPEN | NH3:3745 | AIR:MODERATE | PUMP:OFF | CIRC_PUMP:OFF | UV:OFF | PELTIER:OFF | OVR_PUMP:0 | OVR_UV:0 | OVR_PELTIER:0 | OVR_VALVE:0
```

### Serial Commands (Pi → ESP32)
```
UV_ON / UV_OFF
VALVE_ON / VALVE_OFF
PUMP_ON / PUMP_OFF
COOL_MAX / COOL_OFF
MOVE {steps} {CW|CCW}      (stepper motor)
SPEED {microseconds}        (stepper speed)
RESET_OVERRIDE              (release all manual overrides)
RESET_PUMP / RESET_UV / RESET_PELTIER / RESET_VALVE
PING                        (replies PONG)
```

### Shared Memory Files (Pi internal IPC)
All files live in `/dev/shm/` (RAM disk — fast, non-persistent):
```
crayfish_water_status.json   ← water_monitor.py writes sensor data here
crayfish_water_cmd.json      ← main.js writes commands here, water_monitor.py reads
crayfish_status.json         ← main.py writes camera/detection status here
crayfish_config.json         ← motor zones, schedule, detection_paused flag
crayfish_frame.jpg           ← live camera JPEG frame (updated ~30fps)
crayfish_snapshot.jpg        ← last motion detection snapshot
crayfish_motor_cmd.json      ← motor run commands from dashboard
```

---

## 5. Sensor-Actuator Logic

### Pair 1: Camera → NEMA17 Stepper (Feeding)
- Camera detects crayfish in left or right zone
- `drop_food()` in `main.py` is triggered
- **Homing sequence (every feed):**
  1. Rotate CCW 1600 steps (full rotation) → guaranteed home position
  2. Wait 3 seconds
  3. Rotate CW 800 steps → food hole opens, food drops
  4. Wait 2 seconds
  5. Rotate CCW 800 steps → return to home
- Schedule: only feeds between `activation_start` and `activation_end` times from config

### Pair 2: Turbidity → UV Sterilizer
- Turbidity > 2000 NTU → UV ON
- Turbidity ≤ 2000 NTU → UV OFF
- UV is controlled via relay (active LOW: LOW = lamp ON)

### Pair 3: MQ-137 Ammonia → Submersible Water Pump (220V)
- Ammonia raw ADC > 5500 → CRITICAL → Pump ON
- Ammonia 5000–5500 → HIGH NH3 → Pump stays OFF (warning only)
- Ammonia 1200–5000 → MODERATE
- Ammonia < 1200 → LOW
- Pump uses 220V relay — active LOW

### Pair 4: Water Flow YF-S201 → Solenoid Valve
- YF-S201 is mounted INLINE on filtration tube outside the tank (NOT submerged)
- Water from tank → filter pump → through YF-S201 → through solenoid → back to tank
- Flow detected (pulseCount > 0) → Solenoid stays OPEN (normal filtration)
- No flow for 5 seconds (`noFlowTimeout = 5000ms`) → Solenoid CLOSES (safety shutoff — pump may have failed)
- Flow returns → Solenoid reopens automatically

### Pair 5: DS18B20 Temperature → Peltier Cooler TEC1-12706
- DS18B20 is waterproof — fully submerged in tank water
- Temp > 30°C → Peltier ON at power 200 (of 255)
- Temp < 27°C → Peltier OFF
- **Peltier Circulation Pump** (GPIO25) always follows Peltier:
  - `peltierON()` → calls `circPumpON()` automatically
  - `peltierOFF()` → calls `circPumpOFF()` automatically
  - The circulation pump has no separate manual button — Peltier buttons control both
- Cooling setup: two hoses from aquarium, water circulates through Peltier cold plate, returns to tank

### Pair 6: Camera → DC/Servo Motor (Breeding Transfer)
- When eggs detected (`egg_color = True`) → motor activates to physically move crayfish
- Still in development

---

## 6. Manual Override System

The ESP32 has manual override flags for each actuator:
```
overridePump    = false
overrideUV      = false
overridePeltier = false
overrideValve   = false
```

When a manual command is received (e.g. `UV_ON`):
- The corresponding override flag is set to `true`
- Sensor-driven automation is **disabled** for that actuator
- The actuator stays in the manually-set state until `RESET_OVERRIDE` or `RESET_UV` is sent

The dashboard has two modes:
- **Automated Mode** — ESP32 sensors control all actuators; manual buttons are locked
- **Manual Mode** — User has full control; ESP32 automation is paused for overridden devices

Switching from Manual → Auto mode automatically sends `RESET_OVERRIDE` to ESP32.

---

## 7. Project File Structure

```
/home/pi/
├── crayfish-py/                    ← Python backend (runs on Pi)
│   ├── main.py                     ← Camera detection, motion, feeding, AI
│   ├── serial_broker.py            ← ESP32 USB serial communication
│   ├── water_monitor.py            ← Polls serial, writes status JSON, handles commands
│   └── .env                        ← ROBOFLOW_API_KEY, GEMINI_API_KEY etc.
│
├── crayfish-js/                    ← Node.js web server
│   ├── main.js                     ← Express server, dashboard HTML, all API routes, MongoDB
│   ├── water.html                  ← Secondary water panel page
│   ├── .env                        ← MONGODB_URI, PORT, SHARED_FILE, ESP32_SERIAL_PORT
│   ├── vercel.json                 ← Vercel deployment config (for static version)
│   └── package.json
│
└── ESP32/
    └── combinedcode.ino            ← Arduino IDE sketch for ESP32 (all sensors + actuators)
```

---

## 8. Backend Architecture (Python — crayfish-py/)

### main.py
Handles:
- Raspberry Pi Camera capture loop (~30fps)
- Motion detection via pixel difference (MOG2 background subtraction)
- Snapshot saving on motion
- Crayfish detection pipeline:
  1. Roboflow API (primary) — returns bounding box
  2. Gemini Vision API (fallback) — if Roboflow fails/slow
- Zone classification (left/right based on bbox center vs boundary px)
- `drop_food()` — stepper motor homing + dispensing sequence
- Writes to `/dev/shm/crayfish_status.json`
- Reads motor commands from `/dev/shm/crayfish_motor_cmd.json`
- Image encoding: JPEG at quality 70 (NOT PNG despite `.jpg` extension in old code — must use `cv2.imencode(".jpg", frame, [cv2.IMWRITE_JPEG_QUALITY, 70])`)

### serial_broker.py
Handles:
- Opens `/dev/ttyUSB0` at 115200 baud
- `_parse_status_line()` — parses the `|`-separated serial output from ESP32
- Returns structured dict with all sensor values and actuator states
- `send_water_command(action)` — maps dashboard action names to ESP32 serial commands

### water_monitor.py
Handles:
- Polls serial every 2.5 seconds
- Writes parsed sensor data to `/dev/shm/crayfish_water_status.json`
- Polls `/dev/shm/crayfish_water_cmd.json` for pending commands
- Calls `handle_water_command()` → calls `send_water_command()` → sends to ESP32 via serial

---

## 9. Backend Architecture (Node.js — crayfish-js/)

### main.js
Single file Express server. All HTML is served inline via `res.send()` template literals (local Pi version). The Vercel version uses `res.sendFile()` with a separate `index.html`.

**Key API Endpoints:**
```
GET  /                          ← Main dashboard HTML
GET  /status                    ← Camera/detection status JSON
GET  /api/water/status          ← Sensor data JSON (also triggers MongoDB logging)
POST /api/water/control         ← Send actuator command (blocked in auto mode)
GET  /api/water/mode            ← Get current auto/manual mode
POST /api/water/mode            ← Switch auto/manual mode
GET  /api/water/history?limit=  ← MongoDB history for charts
GET  /api/water/alerts?limit=   ← MongoDB alert log
POST /api/detection/toggle      ← Pause/resume AI detection
GET  /api/detection/status      ← Detection paused state
POST /api/motor/run             ← Manual stepper run
POST /api/config                ← Save motor zones + schedule
GET  /api/config                ← Get current config
GET  /snapshot                  ← Live camera JPEG frame
GET  /snapshot-captured         ← Last motion snapshot
GET  /stream                    ← MJPEG stream
POST /feed                      ← Manual feed trigger
GET  /test                      ← Manual hardware test page
POST /api/test/command          ← Send command to test .ino
GET  /water                     ← Water secondary panel
```

**Config values injected into dashboard HTML via template literals:**
```javascript
${startTimeVal}       // activation_start time
${endTimeVal}         // activation_end time
${zoneLeftSteps}      // motor left zone steps
${zoneLeftDir}        // motor left zone direction (CW/CCW)
${zoneRightSteps}     // motor right zone steps
${zoneRightDir}       // motor right zone direction
${zoneBoundary}       // camera zone split pixel (0-640)
```

---

## 10. MongoDB (Atlas Free Tier)

Connection string in `.env` as `MONGODB_URI`.

### Collection: `waterlogs`
```javascript
{
  timestamp:       Date,
  turbidity_ntu:   Number,
  temperature_c:   Number,
  flow_lpm:        Number,
  total_liters:    Number,
  ammonia_raw:     Number,
  ammonia_status:  String,   // "LOW" | "MODERATE" | "HIGH NH3" | "CRITICAL"
  pump_state:      String,   // "ON" | "OFF"
  uv_state:        String,
  peltier_state:   String,
  circ_pump_state: String,
  valve_state:     String,   // "OPEN" | "CLOSED"
  note:            String,
  connected:       Boolean,
  trigger:         String    // "interval" | "value_change" | "actuator_change"
}
```

### Collection: `alertlogs`
```javascript
{
  timestamp:  Date,
  type:       String,   // "high_ammonia" | "high_temp" | "high_turbidity"
  severity:   String,   // "warning" | "critical"
  value:      Number,
  threshold:  Number,
  note:       String
}
```

### Smart Logging Logic
Data is saved to MongoDB when ANY of these happen:
1. **Actuator state changed** — pump, UV, valve, or peltier flips ON↔OFF → save immediately (trigger: `actuator_change`)
2. **Significant value change** since last save:
   - Ammonia changes ±100 raw units
   - Temperature changes ±0.5°C
   - Turbidity changes ±100 NTU
   - Flow rate changes ±0.2 L/min
   → save immediately (trigger: `value_change`)
3. **Forced interval** — every 20 seconds regardless (trigger: `interval`)

### Alert Thresholds
```
Ammonia > 5000  → warning
Ammonia > 5500  → critical
Temperature > 28°C → warning
Temperature > 30°C → critical
Turbidity > 2000 → warning
Turbidity > 2500 → critical
```

---

## 11. Frontend Dashboard

### Design
- Monday.com-inspired layout
- Dark blue color palette (`--navy: #0b1e3d`, `--accent: #0070f3`, `--accent2: #00b37e`)
- Left sidebar navigation
- Top bar with page title, tunnel URL input, ESP32 connection pill, Auto/Manual mode pill

### Sections (sidebar navigation)
1. **Live Feed** — Camera canvas with bounding box overlay, zone overlay, detection status, motion %, Feed Now button, recent alerts, ammonia/temperature charts from MongoDB history
2. **Water Sensors** — Detailed cards for each sensor (MQ-137, DS18B20, Turbidity, Water Flow) with Chart.js line charts
3. **Actuators** — Mode banner (auto/manual), 4 actuator cards (UV, Pump, Valve, Peltier) with ON/OFF buttons, override release buttons, command status display
4. **Schedule** — Feeding time window (start/end time)
5. **Motor Zones** — Zone boundary pixel, left/right zone steps + direction, manual motor run
6. **Alerts** — Full alert log from MongoDB
7. **Event Log** — Frontend activity log
8. **Schematic View** — SVG hardware diagram with live sensor readings and actuator state indicators

### Tunnel URL
- Input field in top bar
- Stored in `localStorage` as `tunnel_url`
- Prepended to all API calls as `API_BASE`
- Leave empty for local access (`http://[PI-IP]:3000`)

### Chart.js
- Loaded via CDN: `https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.min.js`
- 6 line charts: ammonia, temperature (×2 in different sections), turbidity, flow
- Data pulled from `/api/water/history?limit=20`
- Refreshed every 15 seconds

### Polling Intervals
```javascript
pollStatus()    every 2000ms   ← camera/detection
pollWater()     every 2500ms   ← sensor data + actuator states
fetchHistory()  every 15000ms  ← MongoDB charts
fetchAlerts()   every 30000ms  ← alert log
fetchFrame()    every 33ms     ← live camera (via snapshot polling, ~30fps)
```

---

## 12. Manual Test Page (`/test`)

Separate hardware validation page at `http://[PI-IP]:3000/test`.

Uses a different `.ino` firmware (test mode — no automation, just raw ON/OFF commands).

**Test page features:**
- Sensor readings display (ammonia, temperature, turbidity, flow)
- ON/OFF buttons for each actuator
- CW/CCW stepper motor buttons (800 steps each click)
- Command log with timestamps
- ESP32 connection indicator

**Test .ino difference from main .ino:**
- No sensor-driven automation
- No override flags
- Simpler command set: `UV_ON/OFF`, `PUMP_ON/OFF`, `VALVE_ON/OFF`, `PELTIER_ON/OFF`, `MOVE_CW`, `MOVE_CCW`, `PING`
- Peltier ON also turns circ pump ON (same as main code)

---

## 13. Deployment Options

### Local (default — Pi network only)
```bash
# Terminal 1
cd crayfish-py && python main.py

# Terminal 2
cd crayfish-js && node main.js

# Access at: http://[PI-IP-ADDRESS]:3000
```

### Public (Cloudflare Tunnel)
```bash
# Terminal 3 (while main.js is running)
cloudflared tunnel --url http://localhost:3000

# Paste the generated https://xxx.trycloudflare.com URL into the dashboard tunnel input
```

### Vercel (frontend static deployment — limited use)
- Requires extracting HTML from `res.send()` into `index.html`
- Replace Express template vars (`${zoneBoundary}` etc.) with `fetchAndApplyConfig()` JS call on load
- Camera stream is slow (0-3fps) over Vercel — not recommended for demo
- Only useful for sharing the UI without the Pi camera

---

## 14. Known Issues / Pending Items

| Issue | Status | Notes |
|---|---|---|
| DS18B20 reading -127°C | Pending | Check GPIO15 wiring + 4.7kΩ pull-up resistor to 3.3V. Old code used GPIO22 — check which pin is actually wired |
| UV not turning off on command | Pending | Command file is written but `water_monitor.py` may not be processing it, or serial drops after first command |
| Peltier not turning off in auto mode | Pending | Room temp likely above 27°C threshold — Peltier can't cool below room temp. May need to lower threshold |
| Solenoid valve ON/OFF not working | Pending | Confirm relay module is connected; same issue as UV |
| MQ-137 stable reading ~3k-3.8k | Pending | Sensor needs 24-48hr preheat for accurate readings; thresholds may need lowering |
| Water flow sensor test | Pending | Was not in water during first test; needs retest with water flowing |
| Live video freeze 5+ seconds | Pending | Occurs during motion detection snapshot save; needs investigation |
| `serial_broker.py` missing CIRC_PUMP field | Pending | `_parse_status_line()` needs to extract `CIRC_PUMP` from serial output |
| `totalLiters = 0` on no-flow | Fixed | Should be removed from `.ino` — was incorrectly resetting volume |

---

## 15. ESP32 Firmware Versions

### Main firmware (`combinedcode.ino`)
- Full automation logic
- Manual override flags
- Smart serial output with all sensor + actuator + override states
- Used for normal operation

### Test firmware (test mode `.ino`)
- No automation
- Simple ON/OFF command handling
- Used only with `/test` page for hardware validation
- Same pin config as main firmware

---

## 16. Environment Variables

### crayfish-py/.env
```
ROBOFLOW_API_KEY=...
ROBOFLOW_MODEL_URL=...
GEMINI_API_KEY=...
```

### crayfish-js/.env
```
MONGODB_URI=mongodb+srv://...
PORT=3000
SHARED_FILE=/dev/shm/crayfish_feed_signal
ESP32_SERIAL_PORT=/dev/ttyUSB0
```

---

## 17. Key Design Decisions

1. **USB not UART for ESP32↔Pi** — UART GPIO had hardware issues in early testing. USB is more stable and simpler.

2. **Shared memory files for IPC** — Python backend and Node.js server communicate through `/dev/shm/` JSON files instead of sockets or APIs. This avoids tight coupling and lets each process run independently.

3. **ESP32 handles all sensor/actuator logic** — Pi only handles camera, AI, and web serving. ESP32 does real-time sensor reads and relay control. This separation prevents camera lag from affecting relay timing.

4. **Active LOW relays** — All relay modules use active LOW logic (LOW signal = relay ON). This matches standard relay modules. Initial states are set HIGH on boot to ensure all actuators start OFF.

5. **Manual override flags on ESP32** — Override state is maintained on the ESP32 itself, not just the dashboard. Even if the dashboard disconnects, manual overrides stay active until reset. Override flags are reported back in every serial status line.

6. **Smart MongoDB logging** — Logging only on meaningful changes (actuator flip, significant sensor change, or 20-second fallback) instead of every 10 seconds. This keeps Atlas free tier usage low and makes charts show actual events.

7. **Peltier circ pump always follows Peltier** — No separate manual button for the circ pump to prevent the Peltier from running without water cooling (would overheat).

8. **Stepper homing before every feed** — Full CCW rotation (1600 steps) before dispensing ensures consistent position regardless of any physical movement between feeds.

---

## 18. Project Team

- **Institution:** Technological University of the Philippines — Taguig (TUP Taguig)
- **Course:** Bachelor of Science in Information Technology
- **Section:** BSIT-S-3A-T (Third Year)
- **Group:** Group 6
- **Supervisor:** Prof. Nestor Valdez
- **System name:** CrayCheck v2.3
