# BatteryTwin — Digital Twin-Enabled Battery Health & Charging Optimization

> **Final-Year Major Project** | Real-time IoT battery monitoring with AI-powered health prediction.

---

## System Overview

```
┌──────────────────────────────────────────────────────────────────────┐
│  ESP32 + INA219 + DHT11 + OLED + Relay                              │
│  (or Python Simulator when USE_SIMULATOR=true)                       │
└─────────────────────┬────────────────────────────────────────────────┘
                      │ MQTT  chargex/battery/data
                      ▼
┌──────────────────────────────────────────────────────────────────────┐
│  Mosquitto MQTT Broker  (localhost:1883)                             │
└─────────────────────┬────────────────────────────────────────────────┘
                      │
                      ▼
┌──────────────────────────────────────────────────────────────────────┐
│  FastAPI Backend  (localhost:8000)                                   │
│  LangGraph Multi-Agent Pipeline                                      │
│  SOH Agent → RUL Agent → Charging Agent → Coordinator Agent         │
│  Relay Controller (safety gate)                                      │
│  PostgreSQL Database                                                 │
│  WebSocket broadcast (/ws)                                          │
└────────────────────────────┬─────────────────────────────────────────┘
                             │
                             ▼
                  ┌─────────────────────┐
                  │ React Dashboard     │
                  │ localhost:3000      │
                  │ Live metrics, twin  │
                  │ state, AI recs      │
                  └─────────────────────┘
```

---

## Hardware Components

| Component | Purpose |
|---|---|
| ESP32 | Microcontroller — WiFi, sensor reading, relay control |
| INA219 | Voltage + current measurement (I2C) |
| DHT11 | Temperature + humidity sensor |
| OLED (SSD1306 128x64) | Local display of live readings |
| 5V Relay Module | Physically cuts charging when unsafe |
| LM2596 Buck Converter | Steps down 9V adapter to 5V |
| 7.4V 18650 Li-ion Battery | Battery under test (3000mAh, 2S) |
| 9V 2A Adapter | Charger input |
| Fuse + Switch | Safety and manual power control |

---

## Hardware Wiring

### ESP32 Pin Connections

| ESP32 Pin | Connected To |
|---|---|
| GPIO 21 (SDA) | INA219 SDA, OLED SDA |
| GPIO 22 (SCL) | INA219 SCL, OLED SCL |
| GPIO 4 | DHT11 DATA |
| GPIO 26 | Relay IN |
| 3.3V | INA219 VCC, DHT11 VCC, OLED VCC |
| GND | Common GND rail |
| USB | PC (power + programming) |

### INA219 Connections

| INA219 Pin | Connected To |
|---|---|
| VCC | ESP32 3.3V |
| GND | Common GND |
| SDA | ESP32 GPIO 21 |
| SCL | ESP32 GPIO 22 |
| VIN+ | 9V Adapter(+) after Fuse and Switch |
| VIN- | Relay COM |

### DHT11 Connections

| DHT11 Pin | Connected To |
|---|---|
| VCC | ESP32 3.3V |
| DATA | ESP32 GPIO 4 |
| GND | Common GND |

### OLED Connections

| OLED Pin | Connected To |
|---|---|
| VCC | ESP32 3.3V |
| GND | Common GND |
| SDA | ESP32 GPIO 21 |
| SCL | ESP32 GPIO 22 |

### Relay Connections

| Relay Pin | Connected To |
|---|---|
| VCC | 5V (LM2596 output) |
| GND | Common GND |
| IN | ESP32 GPIO 26 |
| COM | INA219 VIN- |
| NO | Battery 7.4V (+) |

### LM2596 Buck Converter

| LM2596 Pin | Connected To |
|---|---|
| VIN+ | 9V Adapter(+) after Switch |
| VIN- | Common GND |
| OUT+ | 5V rail (Relay VCC) |
| OUT- | Common GND |

### Power Circuit

```
9V Adapter(+) → Fuse → Switch → INA219 VIN+
                              → LM2596 VIN+

LM2596 OUT(+) → 5V rail → Relay VCC
INA219 VIN-   → Relay COM → Relay NO → Battery(+) 7.4V

9V Adapter(-) → Common GND ← Battery(-) ← ESP32 GND
```

---

## OLED Display

The OLED shows live readings updated every 2 seconds:
```
-- BatteryTwin --
Volt : 7.420 V
Curr : 850.00 mA
Pwr  : 7140.00 mW
Temp : 28.0 C
SOC:65%  Rly:ON
```

---

## Software Setup

### Prerequisites

| Tool | Version |
|---|---|
| Python | 3.11+ |
| Node.js | 18+ |
| PostgreSQL | 18 |
| Mosquitto MQTT | 2.0+ |
| Arduino IDE | 2.x |

### Arduino Libraries (install via Library Manager)

| Library | Author |
|---|---|
| Adafruit INA219 | Adafruit |
| DHT sensor library | Adafruit |
| Adafruit Unified Sensor | Adafruit |
| Adafruit SSD1306 | Adafruit |
| Adafruit GFX Library | Adafruit |
| PubSubClient | Nick O'Leary |
| ArduinoJson | Benoit Blanchon |

---

## Running the System

### Step 1 — Start MQTT Broker
```powershell
net start mosquitto
```

### Step 2 — Start Database
```powershell
net start postgresql-x64-18
```

### Step 3 — Start Backend
```powershell
cd backend
.\venv\Scripts\Activate.ps1
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

### Step 4 — Start Frontend
```powershell
cd dashboard
npm start
```

### Step 5 — Flash ESP32
1. Open `esp32/battery_sensor/battery_sensor.ino` in Arduino IDE
2. Edit WiFi credentials and MQTT broker IP in CONFIGURATION section
3. Upload to ESP32
4. Open Serial Monitor at 115200 baud

### Step 6 — Switch to Hardware Mode
In `backend/.env` set:
```env
USE_SIMULATOR=false
```
Then restart the backend.

---

## Configuration

### ESP32 Firmware (`esp32/battery_sensor/battery_sensor.ino`)

```cpp
const char* WIFI_SSID     = "YOUR_WIFI_NAME";
const char* WIFI_PASSWORD = "YOUR_WIFI_PASSWORD";
const char* MQTT_BROKER   = "YOUR_PC_IP";  // run ipconfig to find
```

### Backend (`.env`)

```env
USE_SIMULATOR=false        # false = real hardware, true = simulator
MQTT_BROKER_HOST=localhost # your PC IP
DB_PASSWORD=yourpassword
RELAY_MAX_TEMP_C=45.0
RELAY_MIN_VOLTAGE_V=6.0
RELAY_MAX_VOLTAGE_V=8.45
RELAY_MAX_CURRENT_A=3.0
```

---

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Health check |
| GET | `/health` | Detailed system health |
| GET | `/docs` | Swagger UI |
| GET | `/api/twin/state` | Current Digital Twin state |
| GET | `/api/twin/history` | Twin history |
| GET | `/api/battery/latest` | Latest sensor reading |
| GET | `/api/battery/history` | Last N readings |
| GET | `/api/agents/latest` | Latest AI recommendations |
| POST | `/api/agents/relay/override` | Manual relay control |
| WS | `/ws` | Real-time WebSocket stream |

---

## AI Agent Pipeline

```
START
  │
SOH Agent       → Estimates State of Health (0–100%)
  │
RUL Agent       → Predicts Remaining Useful Life (cycles)
  │
Charging Agent  → Optimises charging C-rate
  │
Maintenance     → Generates maintenance actions
  │
Coordinator     → Final decision + relay control
  │
END
```

### Relay Safety Thresholds (7.4V Battery)

| Condition | Threshold | Action |
|---|---|---|
| Temperature too high | ≥ 45°C | Relay OFF |
| Voltage overshoot | > 8.45V | Relay OFF |
| Voltage too low | < 6.0V | Relay OFF |
| Current too high | > 3.0A | Relay OFF |
| SOH critical | ≤ 20% | Relay OFF |
| Battery full | SOC ≥ 99.5% | Relay OFF |

---

## MQTT Topics

| Topic | Direction | Description |
|---|---|---|
| `chargex/battery/data` | ESP32 → Backend | Sensor readings every 2s |
| `chargex/relay/control` | Backend → ESP32 | Relay ON/OFF commands |
| `chargex/device/heartbeat` | ESP32 → Backend | Device status every 10s |

---

## Troubleshooting

| Problem | Solution |
|---|---|
| INA219 not found | Check SDA=GPIO21, SCL=GPIO22, VCC=3.3V |
| DHT11 read error | Check DATA=GPIO4, VCC=3.3V |
| OLED not showing | Check SDA=GPIO21, SCL=GPIO22, address=0x3C |
| WiFi not connecting | Check SSID and password, use 2.4GHz only |
| MQTT failed state=-2 | Check broker IP matches PC IP (run ipconfig) |
| Dashboard shows SIMULATOR | Set USE_SIMULATOR=false, restart backend |
| No data in database | Check backend is running, MQTT is connected |
| Relay not clicking | Check VCC=5V (not 3.3V), IN=GPIO26 |

---

## Technology Stack

| Component | Technology |
|---|---|
| Firmware | Arduino C++ (ESP32) |
| IoT Transport | MQTT (Paho + Mosquitto) |
| Backend | Python FastAPI |
| Multi-Agent AI | LangGraph |
| ML Models | Scikit-learn |
| Database | PostgreSQL + SQLAlchemy |
| Real-time | WebSockets |
| Dashboard | React + Recharts |
# Digital-Twin-Enabled-Battery-Monitoring-System
