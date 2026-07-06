# CrayCheck Hardware Testing Guide
**CrayCheck v2.3 — Group 6, BSIT-S-3A-T, TUP Taguig**

---

## Pre-Test Checklist

Before doing anything, confirm all of these:

- [ ] ESP32 connected to Raspberry Pi via USB cable (`/dev/ttyUSB0`)
- [ ] Relay modules powered — 5V from ESP32 VIN pin
- [ ] 12V PSU connected and switched ON (powers Peltier, Solenoid Valve, Circ Pump, Stepper)
- [ ] 220V connections ready for UV Sterilizer and Main Water Pump ⚠️ **be careful**
- [ ] DS18B20 data wire confirmed on **GPIO15**, with **4.7kΩ pull-up resistor** between data wire and **3.3V** (not 5V)
- [ ] Raspberry Pi is powered on and connected to your network
- [ ] You can SSH into the Pi or have a keyboard/monitor connected

---

## Sensor Thresholds Reference

These are the values the system uses to make decisions. Know these before testing.

### MQ-137 Ammonia Sensor (GPIO35)
| Raw ADC Value | Status | Action |
|---|---|---|
| < 1200 | LOW | Nothing |
| 1200 – 3599 | MODERATE | Nothing |
| 3600 – 3799 | HIGH NH3 | Warning only, pump stays OFF |
| ≥ 3800 | CRITICAL | **Main Water Pump turns ON** |

> **Note:** MQ-137 needs 24–48 hours of continuous power for accurate gas readings. Fresh out of the box it will read 3000–3800 stably regardless of gas present. This is normal.

### DS18B20 Temperature Sensor (GPIO15)
| Temperature | Action |
|---|---|
| > 30°C | **Peltier Cooler ON** (power 200/255) + Circ Pump ON |
| 27°C – 30°C | Hold current state (no change) |
| < 27°C | **Peltier Cooler OFF** + Circ Pump OFF |

> **Error value:** If DS18B20 reads **-127°C** — sensor is not detected. Check GPIO pin and pull-up resistor before proceeding.

### Turbidity Sensor (GPIO34)
| Raw ADC Value | Status | Action |
|---|---|---|
| ≤ 2000 | CLEAR | UV Sterilizer OFF |
| > 2000 | CLOUDY | **UV Sterilizer ON** |

### Water Flow Sensor YF-S201 (GPIO27)
| Condition | Action |
|---|---|
| pulseCount > 0 (flow detected) | Solenoid Valve stays OPEN |
| No flow for **5 seconds** | **Solenoid Valve CLOSES** |
| Flow resumes | Solenoid Valve OPENS again |

> **Note:** YF-S201 must be mounted **inline on the filtration tube outside the tank**, not submerged. Needs actual water flowing through it to generate pulses.

### MongoDB Alert Thresholds (logged to Atlas)
| Sensor | Warning | Critical |
|---|---|---|
| Ammonia | > 5000 raw | > 5500 raw |
| Temperature | > 28°C | > 30°C |
| Turbidity | > 2000 NTU | > 2500 NTU |

---

## Step 1 — Hardware Validation (Test Firmware)

> **Goal:** Confirm every relay clicks and every sensor reads — completely independent of Python backend.
> Uses `test-code.ino` which has no automation, just raw ON/OFF commands.

### 1.1 — Flash test firmware

1. Open Arduino IDE
2. Open `test-code.ino`
3. Select board: **ESP32 Dev Module**
4. Select port: whichever COM port the ESP32 is on
5. Upload
6. Wait for "Done uploading"

### 1.2 — Start Node.js only (no Python yet)

```bash
cd crayfish-js
node main.js
```

You should see:
```
[MongoDB] Connected
```

### 1.3 — Open the test page

In your browser: `http://[PI-IP-ADDRESS]:3000/test`

---

### 1.4 — Test each actuator

For each one: **click ON → listen for relay click → confirm device activates → click OFF → listen for relay click → confirm device deactivates.**

#### UV Sterilizer (Relay → GPIO4)
- [ ] **UV ON** → relay clicks audibly, UV lamp glows
- [ ] **UV OFF** → relay clicks, UV lamp turns off
- ❌ No click → check relay module wiring to GPIO4

#### Main Water Pump / NH3 Pump (Relay → GPIO26)
- [ ] **Pump ON** → relay clicks, pump hums/runs
- [ ] **Pump OFF** → relay clicks, pump stops
- ❌ No click → check relay module wiring to GPIO26

#### Solenoid Valve (Relay → GPIO14)
- [ ] **Valve ON** → relay clicks, valve opens (may hear valve click too)
- [ ] **Valve OFF** → relay clicks, valve closes
- ❌ No click → check relay module wiring to GPIO14, confirm 12V PSU is on

#### Peltier Cooler (BTS7960 H-Bridge → RPWM=GPIO16, LPWM=GPIO17)
- [ ] **Peltier ON** → Peltier cold plate becomes cold, fan/circulation pump starts
- [ ] **Peltier OFF** → Peltier stops, cold plate returns to room temp
- ❌ Nothing happens → check R_EN=GPIO18 and L_EN=GPIO19 wiring

#### Peltier Circulation Pump (Relay → GPIO25)
- Turns ON/OFF automatically with Peltier in both test and main firmware
- [ ] Confirm it spins when Peltier ON
- [ ] Confirm it stops when Peltier OFF
- ❌ Peltier works but circ pump doesn't → check relay wiring to GPIO25

#### NEMA17 Stepper Motor / Feeder (A4988 → STEP=GPIO12, DIR=GPIO2, ENABLE=GPIO13)
- [ ] **CW button** → motor rotates clockwise (800 steps)
- [ ] **CCW button** → motor rotates counter-clockwise (800 steps)
- ❌ No movement → check STEP/DIR/ENABLE wiring, confirm 12V to A4988 VMOT

---

### 1.5 — Check sensor readings on test page

| Sensor | Pin | Expected Reading | Problem if... |
|---|---|---|---|
| Ammonia MQ-137 | GPIO35 | 3000–3800 raw ADC | Shows 0 → wiring issue |
| Temperature DS18B20 | GPIO15 | ~25–30°C (room temp) | Shows -127 → GPIO pin wrong or no pull-up |
| Turbidity | GPIO34 | Any ADC number | Shows 0 → wiring issue |
| Water Flow | GPIO27 | 0 (no water yet) | Normal — retest with water |

#### If DS18B20 shows -127°C:
1. Power off ESP32
2. Trace the sensor data wire physically — confirm it goes to **GPIO15**
3. If it goes to GPIO22 (old wiring), change `#define DS18B20_PIN 15` to `22` in `combinedcode.ino` and reflash
4. Confirm **4.7kΩ resistor** is between the data wire and **3.3V rail** (not 5V)
5. Reflash and recheck

---

### ✅ Step 1 Pass Criteria

- Every relay clicks on both ON and OFF commands
- Motor moves both CW and CCW
- Sensors show non-zero values
- DS18B20 shows a realistic room temperature (not -127)

**Do not move to Step 2 until all hardware passes here.**

---

## Step 2 — Manual Mode (Main Firmware + Full Backend)

> **Goal:** Confirm the full software command chain works.
> Flow: Dashboard button → `main.js` → command file → `water_monitor.py` → `serial_broker.py` → ESP32 serial → relay.

### 2.1 — Flash main firmware

1. Open Arduino IDE
2. Open `combinedcode.ino`
3. Upload to ESP32
4. Wait for "Done uploading"

### 2.2 — Start both backend processes

Open **two separate terminals** on the Pi:

**Terminal 1 — Python backend:**
```bash
cd crayfish-py
python main.py
```

Watch for these lines on startup:
```
[BROKER] Serial opened: /dev/ttyUSB0 @ 115200 baud
[BROKER] ✓ Ping OK -> PONG
```

If you see `✗ Ping` or serial error:
- Check USB cable is connected
- Run `ls /dev/ttyUSB*` to confirm the port exists
- Check `.env` file has `ESP32_SERIAL_PORT=/dev/ttyUSB0`

**Terminal 2 — Node.js server:**
```bash
cd crayfish-js
node main.js
```

### 2.3 — Open the main dashboard

`http://[PI-IP-ADDRESS]:3000`

### 2.4 — Navigate to the Actuators page

Click **Actuators** in the left sidebar.

> Use the **Actuators page** for manual testing — not the Schematic View.
> The Schematic View is read-only (shows live states visually).
> The actual ON/OFF control buttons are on the Actuators page.

### 2.5 — Switch to Manual Mode

Click the **Auto/Manual pill** in the top bar.

- It should turn **amber/yellow** and say **MANUAL**
- The actuator ON/OFF buttons should now be **enabled** (not greyed out)

---

### 2.6 — Test each actuator from the dashboard

**Keep Terminal 1 visible.** For every button click, you should see logs like:
```
[WATER] Sent: UV_OFF
[WATER] Replies: OK:UV_OFF
```

#### UV Sterilizer
1. Click **UV ON**
   - [ ] Terminal: `Sent: UV_ON` → `Replies: OK:UV_ON`
   - [ ] Relay clicks, lamp turns on
   - [ ] Dashboard state shows ON
2. Click **UV OFF**
   - [ ] Terminal: `Sent: UV_OFF` → `Replies: OK:UV_OFF`
   - [ ] Relay clicks, lamp turns off
   - [ ] Dashboard state shows OFF

#### Main Water Pump
1. Click **Pump ON**
   - [ ] Terminal: `Sent: PUMP_ON` → `Replies: OK:PUMP_ON`
   - [ ] Relay clicks, pump runs
2. Click **Pump OFF**
   - [ ] Terminal: `Sent: PUMP_OFF` → `Replies: OK:PUMP_OFF`
   - [ ] Relay clicks, pump stops

#### Solenoid Valve
1. Click **OPEN**
   - [ ] Terminal: `Sent: VALVE_ON` → `Replies: OK:VALVE_ON`
   - [ ] Relay clicks
2. Click **CLOSE**
   - [ ] Terminal: `Sent: VALVE_OFF` → `Replies: OK:VALVE_OFF`
   - [ ] Relay clicks

#### Peltier Cooler
1. Click **ON MAX**
   - [ ] Terminal: `Sent: COOL_MAX` → `Replies: OK:COOL_MAX`
   - [ ] Peltier activates, circ pump starts spinning
2. Click **OFF**
   - [ ] Terminal: `Sent: COOL_OFF` → `Replies: OK:COOL_OFF`
   - [ ] Peltier stops, circ pump stops

### 2.7 — Test Override Release

After manually turning some actuators ON:
- [ ] Click **↺ Release All Overrides**
- [ ] Terminal: `Sent: RESET_OVERRIDE` → `Replies: OK:RESET_OVERRIDE`
- [ ] ESP32 releases all manual flags — sensors take back control

### 2.8 — Confirm Auto Mode blocks manual commands

- Switch mode pill back to **AUTO** (green)
- Try clicking any actuator ON/OFF button
- [ ] Toast notification appears: *"Switch to Manual mode first"*
- [ ] Terminal shows: `[CONTROL] Blocked 'uv_on' — system is in AUTOMATED mode`
- [ ] No relay click

---

### ✅ Step 2 Pass Criteria

- Every actuator responds to ON and OFF from the dashboard
- Terminal shows both `Sent:` and `Replies:` for every command
- Override release works
- Auto mode correctly blocks manual button presses

#### Troubleshooting Step 2

| Symptom | Cause | Fix |
|---|---|---|
| No terminal output at all when clicking | `water_monitor.py` not running | Make sure `python main.py` is running in Terminal 1 |
| Terminal shows `Sent:` but no `Replies:` and no relay click | Wrong firmware on ESP32 | Confirm `combinedcode.ino` is flashed, not `test-code.ino` |
| Terminal shows nothing after clicking | Command file not being read | Wait up to 2.5 seconds — `water_monitor.py` polls every 2.5s |
| Dashboard says "Blocked — switch to Manual first" | Still in Auto mode | Click the mode pill in the top bar to switch to Manual |

---

## Step 3 — Auto Mode (Sensor-Driven Automation)

> **Goal:** Confirm the ESP32 sensor automation works without any dashboard input.
> In auto mode, the ESP32 reads sensors every 1 second and controls actuators by itself.

### 3.1 — Switch to Auto Mode

Click the mode pill → it turns **green** and says **AUTO**.

This automatically sends `RESET_OVERRIDE` to the ESP32 — all manual override flags are cleared and sensors take control.

You do not need to press any buttons. Just observe.

---

### 3.2 — Test Turbidity → UV Sterilizer

**Threshold: turbidity raw ADC > 2000 → UV ON**

1. Check current turbidity reading on the Water Sensors page
2. If the tank has no water yet, turbidity may already read above 2000
3. To trigger manually: stir the water or partially block the sensor probe

- [ ] Turbidity reading goes above 2000 on dashboard
- [ ] UV lamp turns ON automatically (no button pressed)
- [ ] UV state shows ON on Actuators/Schematic page
- [ ] When turbidity drops below 2000 → UV turns OFF automatically

---

### 3.3 — Test Temperature → Peltier Cooler

**Threshold: temp > 30°C → Peltier ON | temp < 27°C → Peltier OFF**

> DS18B20 must NOT be reading -127°C before attempting this test.

1. Submerge DS18B20 probe in warm water heated above 30°C

- [ ] Temperature reading on dashboard goes above 30°C
- [ ] Peltier turns ON automatically
- [ ] Circ pump turns ON at the same time
- [ ] Peltier state shows ON on dashboard

2. Let water cool, or switch to cold water below 27°C

- [ ] Temperature drops below 27°C on dashboard
- [ ] Peltier turns OFF automatically
- [ ] Circ pump turns OFF at the same time

> If room temperature is above 27°C, Peltier will never trigger the OFF threshold on its own — this is expected. Use a thermometer and cold water to bring the probe reading below 27°C.

---

### 3.4 — Test Ammonia → Main Water Pump

**Threshold: ammonia raw ADC > 3800 → Pump ON**

> MQ-137 needs 24–48 hours preheat for accurate gas detection.
> For testing the logic only, temporarily lower `AMMONIA_CRITICAL` in `combinedcode.ino` to just below your current stable reading, reflash, confirm pump triggers, then reflash with original values.

1. Watch the ammonia raw value on the Water Sensors page
2. If it reaches 3800 (or you lower the threshold to match) → pump turns ON

- [ ] Ammonia status shows CRITICAL on dashboard
- [ ] Main water pump turns ON automatically
- [ ] When value drops below threshold → pump turns OFF

---

### 3.5 — Test Water Flow → Solenoid Valve

**Threshold: no flow for 5 seconds → Solenoid CLOSES**

> Requires water in the tank and the filter/circulation pump running.

1. Fill the tank with water
2. Turn on the filter pump — water flows through YF-S201 inline sensor

- [ ] Flow rate shows a non-zero value (e.g. `1.2 L/min`) on dashboard
- [ ] Solenoid state shows OPEN

3. Turn off the filter pump
4. Wait **5 seconds**

- [ ] Solenoid state changes to CLOSED automatically
- [ ] Relay click heard

5. Turn filter pump back on

- [ ] Flow resumes, solenoid OPENS again automatically

---

### 3.6 — Test Camera → Feeder (NEMA17)

**Trigger: crayfish detected in frame during allowed feeding window → motor dispenses food**

1. Go to the **Schedule** page and confirm current time is within `activation_start` and `activation_end`
   - Or temporarily set start to `00:00` and end to `23:59` to allow all-day feeding
2. Go to the **Live Feed** page
3. Make sure detection is **Active** (not paused)
4. Place a crayfish or a similarly shaped object in front of the camera
5. Wait for motion to trigger the detection pipeline (motion threshold: 5000px changed)

- [ ] Detection status shows "Motion detected — scanning…"
- [ ] Roboflow or Gemini runs (see Terminal 1 logs)
- [ ] If crayfish detected → stepper motor runs the feed sequence
- [ ] Snapshot appears on dashboard
- [ ] Zone (left/right) shows correctly based on where the crayfish was in frame

---

### ✅ Step 3 Pass Criteria

- All 5 sensor-actuator pairs trigger automatically without pressing buttons
- Dashboard updates reflect actuator state changes in real time
- MongoDB charts show historical data populating

---

## Full System Flow Summary

```
AUTO MODE
─────────────────────────────────────────────────────────────
ESP32 reads sensors every 1 second
  │
  ├─ Turbidity > 2000      → UV Sterilizer ON
  ├─ Turbidity ≤ 2000      → UV Sterilizer OFF
  │
  ├─ Ammonia > 3800        → Main Water Pump ON
  ├─ Ammonia ≤ 3800        → Main Water Pump OFF
  │
  ├─ Temp > 30°C           → Peltier ON + Circ Pump ON
  ├─ Temp < 27°C           → Peltier OFF + Circ Pump OFF
  │
  ├─ Flow detected         → Solenoid OPEN
  └─ No flow for 5s        → Solenoid CLOSE

water_monitor.py reads serial every 2.5s
  └─ Writes to /dev/shm/crayfish_water_status.json

main.js serves /api/water/status
  └─ Dashboard polls every 2.5s → updates display

main.py camera loop (~10fps)
  └─ Motion detected → Roboflow/Gemini → crayfish found → drop_food()


MANUAL MODE
─────────────────────────────────────────────────────────────
Dashboard (Actuators page) button clicked
  │
  └─ POST /api/water/control { action: "uv_off" }
       │
       └─ main.js writes to /dev/shm/crayfish_water_cmd.json
            │
            └─ water_monitor.py reads file every 2.5s
                 │
                 └─ maps "uv_off" → "UV_OFF"
                      │
                      └─ serial_broker.py sends "UV_OFF\n" to ESP32
                           │
                           └─ ESP32 sets overrideUV=true, relay clicks
                                └─ replies "OK:UV_OFF"

Switching Manual → Auto:
  └─ Sends RESET_OVERRIDE → ESP32 clears all override flags → sensors take back control
```

---

## Quick Fault Reference

| Symptom | Most Likely Cause |
|---|---|
| No terminal log when clicking dashboard button | `main.py` / `water_monitor.py` not running |
| `Sent:` in terminal but no relay click | Wrong firmware on ESP32 (test vs main) |
| `Sent:` but no `Replies:` line | ESP32 received it but didn't reply — check firmware |
| DS18B20 reads -127°C | GPIO pin wrong (should be GPIO15) or missing pull-up resistor |
| Peltier never turns OFF in auto | Room temp above 27°C — use cold water to test threshold |
| Flow sensor reads 0 with water flowing | GPIO27 interrupt wiring issue on YF-S201 |
| Ammonia never triggers | Sensor needs 24–48h preheat — expected for new sensor |
| Camera video freezes on motion | Check Terminal 1 — likely feeding sequence running (`drop_food`) |
| Dashboard shows "Blocked — switch to Manual" | Auto mode is active — click the mode pill first |

---

---

## Code Changes Made (Hardware Testing Session 1)

These are the files modified after the first hardware test. Listed here for reference when reviewing git history.

FILES THAT HAVE CHANGES
Files WITH changes (4 files):

combinedcode.ino
serial_broker.py
water_monitor.py
main.py


---

### `combinedcode.ino`
**What changed:** Ammonia thresholds lowered to match real sensor readings.

| | Before | After |
|---|---|---|
| `AMMONIA_NORMAL` | 5000 | 3600 |
| `AMMONIA_CRITICAL` | 5500 | 3800 |

**Why:** Sensor was reading stable 3000–3800 raw ADC. Old thresholds were unreachable so the pump never triggered and ammonia status never went above MODERATE.

---

### `crayfish-py/serial_broker.py`
**What changed:** Three fixes in one file.

**Fix 1 — Reply wait reduced from 2 lines to 1**
```python
# Before
def send_raw_command(command, expect_reply_lines=2, label="BROKER"):

# After
def send_raw_command(command, expect_reply_lines=1, label="BROKER"):
```
**Why:** The ESP32 sends exactly 1 reply line per command (e.g. `OK:UV_OFF`). Waiting for 2 lines meant the code blocked for the full 15-second serial timeout every single command. During that 15 seconds the serial lock was held, so any next command arriving got read from the file, deleted, then dropped because the port was still busy.

**Fix 2 — Command reply timeout reduced to 3 seconds**
```python
# Added inside send_raw_command — temporarily overrides the 15s connection timeout
ser.timeout = 3   # only during command reply wait
# Restored in finally block after reply received
```
**Why:** Even with 1 reply line, if the ESP32 misses responding (e.g. busy running the stepper motor), the code should fail fast in 3 seconds instead of stalling for 15 seconds and blocking all subsequent commands.

**Fix 3 — MOVE command format corrected**
```python
# Before — wrong, ESP32 doesn't understand this
command = f"MOVE_{direction}"   # sent "MOVE_CW" or "MOVE_CCW"

# After — matches what combinedcode.ino actually parses
command = f"MOVE {steps} {direction}"   # sends "MOVE 800 CW"
```
**Why:** The ESP32 firmware parses `cmd.startsWith("MOVE ")` and extracts steps and direction by space position. The old format `MOVE_CW` never matched, so all motor commands from Python (feeding, manual run) were silently ignored.

**Fix 4 — Peltier command name remap added**
```python
# Added remap so old-style names still work if called from anywhere
remap = {
    "PELTIER_ON":  "COOL_MAX",
    "PELTIER_OFF": "COOL_OFF",
}
```
**Why:** Safety net. `combinedcode.ino` only handles `COOL_MAX` and `COOL_OFF` — it has no handler for `PELTIER_ON` or `PELTIER_OFF`. This remap ensures that even if something calls the wrong name, it gets corrected before hitting the serial port.

---

### `crayfish-py/water_monitor.py`
**What changed:** Peltier action mapping corrected.

```python
# Before — sent wrong command name to ESP32
"cool_max": "PELTIER_ON",
"cool_off": "PELTIER_OFF",

# After — matches what ESP32 firmware actually handles
"cool_max": "COOL_MAX",
"cool_off": "COOL_OFF",
```
**Why:** This was the main reason Peltier OFF never worked in manual mode. The dashboard sends `cool_max` / `cool_off`. `water_monitor.py` was mapping those to `PELTIER_ON` / `PELTIER_OFF`, which the ESP32 firmware has no handler for — so the command arrived, got no match, and nothing happened. No relay click, no reply.

---

### `crayfish-py/main.py`
**What changed:** Two fixes.

**Fix 1 — Snapshot save moved inside detection thread**
```python
# Before — snapshot saved in main camera loop (blocking)
imwrite(tmp_snap, frame_bgr.copy())
os.replace(tmp_snap, snapshot_file)
last_snapshot_ts = time.time()
threading.Thread(target=run_detection, ...).start()

# After — snapshot saved inside the thread (non-blocking for camera loop)
def _detection_with_snapshot(f, mv):
    global last_snapshot_ts
    tmp_snap = snapshot_file + ".tmp"
    imwrite(tmp_snap, f)
    os.replace(tmp_snap, snapshot_file)
    last_snapshot_ts = time.time()
    run_detection(f, mv)

threading.Thread(target=_detection_with_snapshot, ...).start()
```
**Why:** The camera loop was saving the snapshot to disk before spawning the detection thread. Even though `imwrite` is fast, any disk I/O in the main loop causes a visible frame drop. Moving it into the thread means the camera loop returns immediately and keeps streaming without interruption.

**Fix 2 — Duplicate `import threading` removed**
```python
# Before — imported twice (lines 4 and 12)
import threading
...
import threading   # duplicate, removed

# After — imported once at line 4 only
```
**Why:** Harmless but unnecessary. Python ignores duplicate imports but it's misleading in the code.

---

### Files NOT changed
These files were reviewed and confirmed correct — no changes needed:

| File | Reason |
|---|---|
| `main.js` | Command flow was already correct. Writes the right action names to the command file. Auto mode blocking logic works. |
| `water.html` | No issues found. |
| `index.html` | No issues found. |
| `serial_broker_main.py` | Reference/backup file — not used in production. Left as-is. |
| `water_monitor_main.py` | Reference/backup file — not used in production. Left as-is. |
| `test-code.ino` | Test firmware — not modified. Used only for Phase 1 hardware validation. |

---

*CrayCheck v2.3 — Last updated after hardware testing session 1*
