# AgriSense: Smart Agriculture System with Plant Disease Detection

AgriSense is an end-to-end intelligent precision agriculture platform combining **ESP32 IoT field automation**, **on-device 10-class DenseNet-121 TFLite plant pathology inference (94.72% validation accuracy)**, **cloud-native AWS serverless pipelines**, and a **cross-platform Flutter application** (Android, iOS, and Web).

---

## System Architecture Overview

```
+---------------------------------+       +---------------------------------------+       +---------------------------+
| ESP32 (Irrigation Node)         |<=====>| Flutter Mobile & Web Application      |<=====>| AWS Serverless Backend    |
| - DHT11 (Temp & Humidity)       | Wi-Fi | - Live Soil & Climate Telemetry       | HTTPS | - API Gateway (HTTP REST) |
| - Capacitive Soil Moisture Probe| HTTP  | - Manual & Auto Pump Controls         |       | - S3 (Plant Image Store)  |
| - 5V Optocoupled Relay + Pump   | Port  | - On-Device 94% DenseNet TFLite Model |       | - SQS (Async Inference)   |
| - FSM & 15s/30s Safety Cutoff   | 80    | - Dynamic AI Agronomist Chatbot       |       | - DynamoDB (Audit Log)    |
| - Local HTTP REST API           |       | - Offline History (SQLite / IndexedDB)|       | - Gemini Cloud AI Q&A     |
+---------------------------------+       +---------------------------------------+       +---------------------------+
```

---

## Hardware Components & Shopping List (Bill of Materials)

Use this checklist to purchase all physical components needed to build and test the **AgriSense ESP32 Smart Irrigation Node**.

> **Note:** Plant disease scanning runs directly through your **smartphone camera** inside the AgriSense Android app using the bundled on-device DenseNet-121 TFLite model — an external ESP32-CAM module is **not required** for normal operation.

### 1. Core Irrigation & Sensor Node Kit (Required)

| # | Component | Exact Specification / What to Ask For | Qty | ESP32 Pin | Purpose |
|:-:|:----------|:--------------------------------------|:---:|:----------|:--------|
| 1 | **ESP32 Development Board** | **ESP32 DevKit v1 / DevKitC v4** (30-pin or 38-pin, Wi-Fi + BLE, CP2102 or CH340 USB-to-Serial) | 1 | — | Main microcontroller running sensor filtering, safety FSM, and REST API (`port 80`) |
| 2 | **USB Data Cable** | **Micro-USB or USB-C Data Cable** (match the USB connector on your specific ESP32 board) | 1 | USB | Flashing firmware and Serial Monitor debugging |
| 3 | **Capacitive Soil Moisture Sensor** | **Capacitive Soil Moisture Sensor Module v1.2 or v2.0** (3-pin analog `VCC`, `GND`, `AOUT/SIG`, 3.3V–5V) | 1 | `GPIO 34` (`ADC1_CH6`) | Measures volumetric soil moisture without probe corrosion |
| 4 | **Temp & Humidity Sensor** | **DHT11 3-Pin Sensor Module PCB** (or **DHT22**; 3-pin breakout has built-in pull-up resistor) | 1 | `GPIO 4` | Measures ambient temperature (°C) and relative humidity (%) |
| 5 | **5V Relay Module** | **1-Channel 5V Relay Module with Optocoupler & High/Low Trigger Jumper** (or 5V SSR / Logic-Level MOSFET) | 1 | `GPIO 26` | Electrically isolates and switches the water pump/valve |
| 6 | **Water Pump or Valve** | **5V or 12V Mini Submersible DC Water Pump** (80–120 L/h) *or* **12V Normally Closed Solenoid Valve** | 1 | Relay `COM` / `NO` | Delivers water to the plant root zone |
| 7 | **Water Tubing** | **Clear Flexible Silicone / Vinyl Hose** (1–2 m, typically **6 mm or 8 mm ID** matching pump nozzle) | 1–2 m | — | Routes water from reservoir to plant pot |
| 8 | **Flyback Protection Diode** | **1N4007 Rectifier Diode** (1A, 1000V) | 1–2 | Across Pump `+` / `-` | Absorbs back-EMF voltage spikes when relay turns off |
| 9 | **ESP32 / Logic Power Supply** | **5V DC ≥ 2A (2.5A recommended) Regulated USB / PSU Adapter** | 1 | `VIN` / USB & Relay `VCC` | Stable power during Wi-Fi spikes and relay switching |
| 10 | **Pump Power Supply** *(for 12V pump)* | **12V DC 1A–2A Power Adapter** + **Female DC Barrel Jack Screw Adapter (5.5 × 2.1 mm)** | 1 | Relay `COM` → Pump `+` | Dedicated power rail for 12V pump or solenoid valve |
| 11 | **Breadboard** | **400-Point or 830-Point Solderless Breadboard** | 1 | — | Clean, solder-free circuit assembly during testing |
| 12 | **Jumper Wires** | **Dupont Jumper Wire Ribbon Packs** (Male-to-Male, Male-to-Female, Female-to-Female, 20 cm) | 1 set each | — | Interconnecting ESP32, sensors, relay, and breadboard |
| 13 | **Resistors & Status LED** | **4.7 kΩ ¼W Resistor** (2×, needed if DHT11 is bare 4-pin) + **5mm LED** & **220 Ω Resistor** (optional external indicator) | 1 small pack | `GPIO 2` (on-board LED) | DHT11 data pull-up & visual pump status indicator |
| 14 | **Connectors & Plant Test Setup** | **2-Pin Screw Terminal Blocks**, **Heat-Shrink Tubing / Electrical Tape**, **Water Reservoir Bottle**, **Potted Tomato Plant** | As needed | — | Safe pump wire splices, calibration in air/water, live field test |

### 2. Optional Hardware (Only for Standalone Edge Camera Reference)

Only purchase these if you intend to experiment with the reference C++ firmware in [`firmware/vision_node/`](firmware/README.md) instead of using your smartphone camera:

| # | Component | Exact Specification | Qty | Purpose |
|:-:|:----------|:--------------------|:---:|:--------|
| 1 | **ESP32-CAM Board** | **AI-Thinker ESP32-CAM with OV2640 2MP Camera & PSRAM** | 1 | Captures leaf frames and runs the ~64 KB INT8 CNN in PSRAM |
| 2 | **USB-to-TTL Programmer** | **ESP32-CAM-MB USB Dock** *or* **FTDI FT232RL USB-to-TTL Adapter (3.3V/5V)** | 1 | Required to flash ESP32-CAM (no built-in USB port) |

### 3. Essential Buying & Safety Tips

- **Buy Capacitive, NOT Resistive:** Ensure the soil probe says **Capacitive v1.2 / v2.0** (flat coated PCB blade). Cheap silver two-prong resistive probes electroplate and rust within days in moist soil.
- **Check Relay Trigger Polarity:** [`irrigation_node.ino`](firmware/irrigation_node/irrigation_node.ino) configures `#define RELAY_ON HIGH` on `GPIO 26`. Ask for a **High/Low level trigger selectable 5V optocoupled relay** (set jumper cap to **`H` / `HIGH`**) or update `RELAY_ON` in firmware if using a standard Active-LOW relay module.
- **Always Install the 1N4007 Flyback Diode:** Place the striped cathode band toward `+12V` (`+5V`) and anode toward `-` (`GND`) across the pump terminals to prevent inductive kickback from resetting the ESP32.
- **Keep Common Ground & Isolate Power:** Tie ESP32 `GND`, sensor `GND`, and relay logic `GND` together, and power the pump from an external supply rather than the ESP32 `3V3` pin.
- **Check Cable Data Capability:** Many phone cables are charge-only and will not detect a COM/USB serial port when flashing the ESP32.

### 4. Quick Pinout Wiring Reference

| Component Pin | Connects to ESP32 Pin | Notes |
|:--------------|:----------------------|:------|
| DHT11 `VCC` / `GND` / `DATA` | `3V3` / `GND` / `GPIO 4` | Add 4.7 kΩ pull-up between `DATA` and `3V3` if bare 4-pin |
| Capacitive Soil `VCC` / `GND` / `AOUT` | `3V3` / `GND` / `GPIO 34` | Must stay on **ADC1** (`GPIO 34`); ADC2 fails when Wi-Fi is active |
| 5V Relay `VCC` / `GND` / `IN` | `5V (VIN)` / `GND` / `GPIO 26` | Relay `COM` → External `+12V`/`+5V`, `NO` → Pump `+`, Pump `-` → Supply `GND` |

See [`docs/wiring.md`](docs/wiring.md) for full ASCII power diagrams and [`docs/hardware-validation-checklist.md`](docs/hardware-validation-checklist.md) for step-by-step bench testing before watering real crops.

---

## Repository Structure

```
├── .github/workflows/          # CI/CD Workflows (Firmware, Backend, Mobile & Web CI, Wokwi)
├── firmware/
│   ├── irrigation_node/        # ESP32 Soil & Climate Sensing, Relay Controller, WebServer
│   ├── vision_node/            # Optional ESP32-CAM TFLite Micro edge inference reference
│   ├── test/                   # Native C++ host-side test suite for pure logic headers
│   ├── diagram.json            # Wokwi simulation circuit diagram
│   └── wokwi.toml              # Wokwi simulation runner configuration
├── ml/
│   ├── notebooks/              # Training & export notebooks (DenseNet-121 94.72% Val Acc)
│   ├── scripts/                # Dataset downloader, training, quantization & C array export
│   ├── models/                 # Trained .h5 / DenseNet TFLite (~7.71 MB) & INT8 CNN (~64 KB)
│   └── edge_model_server.py    # Optional local HTTP TFLite inference server (port 8081)
├── backend/
│   ├── template.yaml           # AWS SAM Infrastructure as Code
│   ├── common_layer/           # Shared Python helper modules & agronomic recommendations
│   ├── handlers/               # AWS Lambda handlers (upload, inference, results, chat)
│   └── tests/                  # Offline moto/pytest integration test harness
├── mobile_app/                 # Flutter cross-platform client (Android, iOS, Web)
│   ├── assets/models/          # Bundled tomato_model_94_accuracy.tflite for offline inference
│   ├── lib/                    # Screens, TFLite conditional services, providers, SQLite storage
│   ├── test/                   # Unit, chat flow, pathology, and widget test suite
│   └── tool/                   # Mock ESP32 local server simulator (esp32_simulator.dart)
└── docs/                       # Architectural blueprints, wiring, demo guide, and checklists
```

---

## Key Capabilities

1. **On-Device High-Accuracy Pathology AI (10 Tomato Classes):**
   - **Mobile Production Engine:** Transfer-learned **DenseNet-121** model trained on `256 × 256` RGB leaf images achieving **94.72% validation accuracy**, exported to TensorFlow Lite ([`tomato_model_94_accuracy.tflite`](mobile_app/assets/models/tomato_model_94_accuracy.tflite), ~7.71 MB) and executed **100% offline on Android/iOS** via `tflite_flutter` / LiteRT (with conditional platform stubs so **Flutter Web builds cleanly without `dart:ffi`**).
   - **Microcontroller Reference Engine:** Compact 4-block INT8 CNN (~61K parameters, ~65 KB FlatBuffer [`model_quant_int8.tflite`](ml/models/model_quant_int8.tflite)) for PSRAM-equipped ESP32-CAM experiments.
2. **Failsafe Irrigation State Machine:**
   - Origin-tracking pump activation (`pumpStartedByAuto` flag).
   - Enforced maximum run-duration auto-shutoff (`15s` auto / `30s` manual) plus `10s` mandatory cooldown prevents root flooding and dry-run burnout.
   - Single-pole IIR exponential moving average (`EMA`) ADC noise filter validated via native C++ host tests.
3. **Dynamic Conversational AI Agronomist:**
   - Multi-turn context-aware chat that adapts to detected leaf pathology, explains diagnoses in plain language when requested, prevents repetitive replies, and lets users clear active leaf context anytime.
   - Works online with Google Gemini API or completely offline via the built-in agronomic prescription engine.
4. **Cloud & Serverless Pipeline:**
   - Event-driven AWS SAM backend (API Gateway, S3, SQS, DynamoDB, Lambda) powered by `ai-edge-litert` with automated `pytest` / `moto` verification.

---

## Quick Start & Documentation

- **Hardware Wiring & Bench Validation:** [`docs/wiring.md`](docs/wiring.md) | [`docs/hardware-validation-checklist.md`](docs/hardware-validation-checklist.md)
- **No-Hardware Software & Wokwi Demo:** [`docs/demo-guide.md`](docs/demo-guide.md)
- **System Architecture & AWS Deployment:** [`docs/architecture.md`](docs/architecture.md) | [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md)
- **Subsystem Guides:** [`firmware/README.md`](firmware/README.md) | [`ml/README.md`](ml/README.md) | [`backend/README.md`](backend/README.md) | [`mobile_app/README.md`](mobile_app/README.md)

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
