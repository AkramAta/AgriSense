# AgriSense: Smart Agriculture & Plant Pathology Platform

AgriSense is an end-to-end precision agriculture system that combines a **standalone cross-platform Flutter app** (Android, iOS, Desktop, and Web), an **on-device 10-class DenseNet-121 TFLite neural network (94.72% validation accuracy)**, a **dynamic conversational AI Agronomist assistant**, **ESP32 automated irrigation hardware**, and an **AWS serverless cloud backend**.

> **Highlights:**
> - **100% Offline-Capable Android App (`v1.0.5+6`)** — Leaf disease scanning and AI agronomy guidance run directly on the phone without requiring a running PC server, internet connection, or external camera hardware.
> - **Smart Irrigation Control & Auto-Demo Mode** — Connects seamlessly to the physical ESP32 field node over local Wi-Fi, or automatically switches to built-in standalone simulation when no hardware is attached.

---

## Mobile App Overview (`mobile_app/`)

The Flutter application (`agrisense_mobile`, `v1.0.5+6`) features a **Material 3** UI (`Forest Green` & `Deep Sky Blue` theme) with custom AgriSense branding, **5 bottom-navigation tabs**, and a **Drawer network diagnostic suite** (`6` screens total):

| Screen / Tab | File | What It Does |
|:-------------|:-----|:-------------|
| **1. Telemetry** | [`sensor_dashboard_screen.dart`](mobile_app/lib/screens/sensor_dashboard_screen.dart) | Live Soil Moisture gauge (`<35%` Dry / `35%–65%` Optimal / `>65%` Saturated), **Raw vs. EMA-Filtered ADC** telemetry, **DHT11 Temperature (°C) & Humidity (%)**, `PUMP ACTIVE` / `PUMP IDLE` status badge, Operational Mode (`AUTO`/`MANUAL`), Origin Tracking, Safety state, pull-to-refresh, polling pause/resume (`2s` interval), and **Standalone Mobile Mode** toggle. |
| **2. Irrigation** | [`irrigation_control_screen.dart`](mobile_app/lib/screens/irrigation_control_screen.dart) | Switch between **`AUTOMATIC`** hysteresis control (`starts < 35%`, `stops >= 65%`) and **`MANUAL OVERRIDE`**, toggle the pump via a large tactile power button, monitor **`15s` Auto / `30s` Manual** safety timeout limits, and clear trips via the **`Safety Auto-Cutoff Tripped`** reset banner. |
| **3. Scanner** | [`disease_diagnosis_screen.dart`](mobile_app/lib/screens/disease_diagnosis_screen.dart) | Capture tomato leaf photos directly via **Camera (`Take Photo`)** or **Gallery (`Upload Photo`)**, classify across **10 tomato foliage conditions** on-device using the bundled 94.72% DenseNet-121 TFLite neural network, view confidence scores, symptoms, chemical/organic/cultural prescriptions, and launch **Consult AI Agronomist on this Case**. |
| **4. History** | [`diagnosis_history_screen.dart`](mobile_app/lib/screens/diagnosis_history_screen.dart) | Persistent local scan audit log backed by **SQLite** on Mobile/Desktop (`sqflite`) and **IndexedDB** on Web (`sqflite_common_ffi_web`), showing disease/health icons, confidence `%`, timestamp, source, swipe-to-delete (`Dismissible`), and confirmation-guarded **Clear All**. |
| **5. AI Chat** | [`chat_screen.dart`](mobile_app/lib/screens/chat_screen.dart) | Context-aware **AI Agronomist Chat** with formatted markdown responses, dismissible active leaf `Context: <condition>` banner (`Clear` button), **Quick Suggestion Chips** (*Help Me*, *Explain Simply*, *Action Steps*, *Alternative Remedies*, *Spray Dosage*, *Irrigation Guard*), cloud Gemini support, and a **multi-turn non-repetitive offline agronomy engine**. |
| **6. Connectivity** *(Drawer)* | [`network_diagnostic_screen.dart`](mobile_app/lib/screens/network_diagnostic_screen.dart) | Configure ESP32 endpoints with one-tap presets (**Android Emulator `10.0.2.2:8080`**, **Web/Localhost `127.0.0.1:8080`**, **Physical ESP32 AP `192.168.4.1`**), run **HTTP latency ping diagnostics** (`ms`), and inspect active scanner status. |

---

## Key Features Built Into the App

### 1. On-Device DenseNet-121 TFLite Disease Scanner (10 Tomato Classes)
- **Model & Training:** Transfer-learned **DenseNet-121** trained at `256 × 256` RGB resolution (`[0.0, 1.0]` normalization) in [`tomato-leaf-disease-94-accuracy.ipynb`](ml/notebooks/tomato-leaf-disease-94-accuracy.ipynb), achieving **94.72% validation accuracy** (`0.1551` validation loss).
- **Native LiteRT Mobile Runtime:** Bundled directly inside the app as [`tomato_model_94_accuracy.tflite`](mobile_app/assets/models/tomato_model_94_accuracy.tflite) (`~7.71 MB`) and executed on-device via `tflite_flutter` ([`tflite_service_io.dart`](mobile_app/lib/services/tflite/tflite_service_io.dart)) with `noCompress("tflite")` configured in Gradle ([`build.gradle.kts`](mobile_app/android/app/build.gradle.kts)).
- **Web & Multi-Platform Compatibility:** Uses conditional Dart exports ([`tflite_service.dart`](mobile_app/lib/services/tflite_service.dart) + [`tflite_service_stub.dart`](mobile_app/lib/services/tflite/tflite_service_stub.dart)) so **Flutter Web** compiles cleanly (`dart2js` & Wasm dry-run) without `dart:ffi`, while also supporting optional remote edge server inference (`ml/edge_model_server.py`) and a secondary pure-Dart CNN/colorimetric fallback ([`agrisense_cnn.dart`](mobile_app/lib/services/agrisense_cnn.dart)).
- **10 Supported Classes:**
  - `Bacterial_spot` • `Early_blight` • `Late_blight` • `Leaf_Mold` • `Septoria_leaf_spot`
  - `Spider_mites Two-spotted_spider_mite` • `Target_Spot` • `Tomato_Yellow_Leaf_Curl_Virus` • `Tomato_mosaic_virus` • `healthy`

### 2. Dynamic Multi-Turn AI Agronomist Chatbot
- **Conversational Intelligence & Offline Fallback:** Implemented in [`GeminiService.sendChatMessage`](mobile_app/lib/services/gemini_service.dart) & [`ChatProvider`](mobile_app/lib/providers/chat_provider.dart). Queries Google Gemini (`gemini-1.5-flash`) when an API key & internet are active (using obfuscated key storage & prompt sanitization in [`EnvConfig`](mobile_app/lib/config/env_config.dart)), and seamlessly uses the built-in **Dynamic Offline Agronomy Engine** offline.
- **Follow-Up & Anti-Repetition Handling:** Distinguishes between direct help requests (`"help me"` → immediate action game plan), confusion/clarification requests (`"I don't understand / explain"` → plain-English explanation + 3 simple steps), step-by-step action plans, organic alternatives, dosage/FRAC rotation intervals, and irrigation rules — tracking `previousBotAnswers` so replies never repeat verbatim.
- **Interactive Context Pill:** Shows the latest scanned disease in chat (`Context: ...`) with a one-tap **`Clear`** button to switch back to general crop questions anytime.

### 3. Failsafe Smart Irrigation & Hardware Resilience
- **Seamless Offline Fallback:** `FarmProvider` automatically transitions to **Standalone Mobile Mode** after 2 unreachable ESP32 polls, keeping Telemetry and Irrigation controls responsive without hardware attached.
- **Deterministic Embedded State Machine:** On physical ESP32 hardware ([`irrigation_logic.h`](firmware/irrigation_node/irrigation_logic.h)), enforces origin tracking (`pumpStartedByAuto`), `15s` auto runtime cutoff, `30s` manual ceiling, `10s` mandatory safety cooldown (`HTTP 429` guard), and exponential moving average (`EMA`) ADC noise filtering.

---

## System Architecture Overview

```
+---------------------------------+       +---------------------------------------+       +---------------------------+
| ESP32 (Irrigation Node)         |<=====>| Flutter App (Android / iOS / Web)     |<=====>| AWS Serverless Backend    |
| - DHT11 (Temp & Humidity)       | Wi-Fi | - Telemetry Dashboard & Standalone Sim| HTTPS | - API Gateway (HTTP REST) |
| - Capacitive Soil Moisture Probe| HTTP  | - Irrigation Mode & Failsafe Controls |       | - S3 (Plant Image Store)  |
| - Pump Output (LED / Opt. Relay)| Port  | - On-Device 94.7% DenseNet TFLite     |       | - SQS (Async Inference)   |
| - FSM & 15s/30s Safety Cutoff   | 80    | - Dynamic AI Agronomist Chat & History|       | - DynamoDB (Audit Log)    |
+---------------------------------+       +---------------------------------------+       +---------------------------+
```

---

## Hardware Components (Essential Shopping List)

These **6 essential parts** are all you need to run live soil & climate telemetry and test AgriSense end-to-end with your phone:

| # | Component | Exact Specification / What to Ask For | Qty | ESP32 Pin | Purpose |
|:-:|:----------|:--------------------------------------|:---:|:----------|:--------|
| 1 | **ESP32 Development Board** | **ESP32 DevKit v1 / DevKitC v4** (Wi-Fi + BLE, CP2102 or CH340 USB-to-Serial) | 1 | — | Runs sensor filtering, safety FSM, and local HTTP REST server (`port 80`) |
| 2 | **USB Data Cable** | **Micro-USB or USB-C Data Cable** (match the port on your ESP32 board) | 1 | USB | Powers the ESP32 and flashes firmware from your PC |
| 3 | **Capacitive Soil Moisture Sensor** | **Capacitive Soil Moisture Sensor Module v1.2 or v2.0** (3-pin `VCC`, `GND`, `AOUT/SIG`) | 1 | `GPIO 34` (`ADC1`) | Measures soil moisture without corrosion *(avoid 2-prong resistive probes)* |
| 4 | **Temp & Humidity Sensor** | **DHT11 3-Pin Sensor Module PCB** (3-pin breakout already has pull-up resistor) | 1 | `GPIO 4` | Measures ambient temperature (°C) and relative humidity (%) |
| 5 | **Jumper Wires** | **Dupont Jumper Wire Pack** (Male-to-Female + Male-to-Male / Female-to-Female) | 1 set | — | Connects sensors to the ESP32 |
| 6 | **Breadboard** | **400-Point or 830-Point Solderless Breadboard** *(optional but recommended)* | 1 | — | Makes sharing the ESP32 `3V3` and `GND` pins across both sensors easy |

### Quick Wiring Summary

| Sensor / Function | Pin Connection | Notes |
|:------------------|:---------------|:------|
| **DHT11** | `VCC → 3V3` • `GND → GND` • `DATA → GPIO 4` | Use a 3-pin PCB module for plug-and-play wiring |
| **Capacitive Soil Sensor** | `VCC → 3V3` • `GND → GND` • `AOUT → GPIO 34` | Keep on `ADC1` (`GPIO 34`); `ADC2` cannot run while Wi-Fi is active |
| **Pump Indicator** | Built-in `GPIO 2` Blue LED *(automatic)* | Mirrors irrigation `ON/OFF` status cleanly without external hardware |

> **Why aren't a 5V Relay, Water Pump, or ESP32-CAM required here?**
> - **Relay & Water Pump (Optional):** The firmware mirrors pump activation onto the ESP32's **built-in LED (`GPIO 2`)** ([`irrigation_node.ino`](firmware/irrigation_node/irrigation_node.ino)) and reports full `ON/OFF` & safety timer telemetry in the app. You only need a **5V relay + DC water pump** later if you want to physically pump water into a pot (see [`docs/wiring.md`](docs/wiring.md)).
> - **ESP32-CAM (Not Needed):** Leaf disease scanning runs directly on your **smartphone camera** using the on-device 94.72% DenseNet TFLite model ([`firmware/vision_node/`](firmware/README.md) is only an optional reference).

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
│   ├── notebooks/              # DenseNet-121 94.72% training & TFLite export notebook
│   ├── scripts/                # Dataset downloader, training, quantization & C array export
│   ├── models/                 # .h5 / DenseNet TFLite (~7.71 MB) & INT8 CNN (~64 KB)
│   └── edge_model_server.py    # Optional local HTTP TFLite inference server (port 8081)
├── backend/
│   ├── template.yaml           # AWS SAM Infrastructure as Code (S3, SQS, DynamoDB, Lambda)
│   ├── common_layer/           # Shared Python helper modules & agronomic recommendations
│   ├── handlers/               # Lambda handlers (upload, inference, results, Gemini chat)
│   └── tests/                  # Offline moto/pytest integration test harness (5 tests)
├── mobile_app/                 # Flutter cross-platform client (Android, iOS, Desktop, Web)
│   ├── assets/
│   │   ├── images/             # App logo & launcher assets
│   │   └── models/             # Bundled tomato_model_94_accuracy.tflite (7.71 MB)
│   ├── lib/
│   │   ├── config/             # Obfuscated EnvConfig & prompt sanitization
│   │   ├── providers/          # FarmProvider, DiagnosisProvider, ChatProvider
│   │   ├── screens/            # 5 main tabs + NetworkDiagnosticScreen
│   │   └── services/           # TfliteService (IO/Web), GeminiService, Esp32Service, StorageService
│   ├── test/                   # 16 unit, chat-flow, leaf diagnosis & widget tests
│   └── tool/                   # Mock ESP32 simulator (esp32_simulator.dart)
└── docs/                       # Architecture blueprints, wiring, demo guide & checklists
```

---

## Running, Testing & Building the App

### 1. Run Locally (with Optional Mock ESP32 Hardware Simulator)
```bash
# Terminal 1 (Optional): Simulate physical ESP32 hardware on 127.0.0.1:8080
dart run mobile_app/tool/esp32_simulator.dart

# Terminal 2: Install dependencies & run Flutter app
cd mobile_app
flutter pub get
flutter run -d chrome      # or target a connected Android device
```

### 2. Verify Code Quality, Tests & Release Builds
```bash
# Mobile / Web verification (16 tests + Web & APK builds)
cd mobile_app
flutter analyze
flutter test --coverage
flutter build web --release
flutter build apk --release

# Serverless backend verification (5 tests)
pytest backend/tests/ -v
```

---

## Documentation Links

- **Hardware Wiring & Bench Validation:** [`docs/wiring.md`](docs/wiring.md) | [`docs/hardware-validation-checklist.md`](docs/hardware-validation-checklist.md)
- **No-Hardware Software & Wokwi Demo:** [`docs/demo-guide.md`](docs/demo-guide.md)
- **System Architecture & AWS Deployment:** [`docs/architecture.md`](docs/architecture.md) | [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md)
- **Subsystem READMEs:** [`mobile_app/README.md`](mobile_app/README.md) | [`firmware/README.md`](firmware/README.md) | [`ml/README.md`](ml/README.md) | [`backend/README.md`](backend/README.md)

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
