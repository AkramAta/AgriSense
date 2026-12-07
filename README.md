# AgriSense: Smart Agriculture System with Plant Disease Detection

An end-to-end smart agriculture platform combining **ESP32 IoT telemetry & irrigation state control**, **on-device plant disease detection via a 10-class DenseNet-121 TFLite model (94.72% validation accuracy)** plus a **64.98 KB INT8 quantized reference CNN**, a **cross-platform Flutter mobile/web application (`v1.0.5+6`)**, a **multi-turn conversational AI Agronomist assistant**, and an **AWS SAM serverless backend** tested with `moto` and `ai-edge-litert`.

Every stage of the pipeline — sensor interface → inference → local persistence / cloud processing → user-facing diagnostics & agronomy prescriptions — is implemented and verified through automated test suites across firmware logic, Python backend, and Flutter mobile/web builds. Where physical hardware or live AWS accounts are not attached during development, exact simulation boundaries are stated clearly below.

---

### Status Legend

Four categories used consistently across all verification tables in this repository — never blurred together:

| Status | Meaning |
|:-------|:--------|
| **VERIFIED** | Executed and observed passing in automated tests, builds, or CI |
| **IMPLEMENTED** | Real, complete source code and infrastructure definitions exist in the repo |
| **SIMULATED** | Validated against Wokwi virtual ESP32 hardware, local REST simulator, `Standalone Mobile Mode`, or `moto`-mocked AWS |
| **PENDING HARDWARE** | Awaits flashing and sensor calibration on physical ESP32 field hardware |

---

## At a Glance

| Item | Details |
|:-----|:--------|
| **Try It Now (No Hardware Needed)** | [docs/demo-guide.md](docs/demo-guide.md) — Flutter Web/Android (`Standalone Mobile Mode`), local Dart ESP32 simulator (`mobile_app/tool/esp32_simulator.dart`), and Wokwi ESP32 circuit simulation |
| **Mobile & Web App (`v1.0.5+6`)** | [`mobile_app/README.md`](mobile_app/README.md) — 5 main tabs + Connectivity Drawer tool, offline SQLite/IndexedDB persistence, bundled on-device DenseNet TFLite APK & Web release |
| **On-Device AI Model** | [`mobile_app/assets/models/tomato_model_94_accuracy.tflite`](mobile_app/assets/models/tomato_model_94_accuracy.tflite) — 10-class DenseNet-121 (**94.72% validation accuracy**, 7.71 MB, 256×256 RGB) |
| **Essential Hardware List** | [Hardware Components](#hardware-components-essential-shopping-list) — clean 8-item kit (ESP32, USB Cable, Soil Sensor, DHT11, 5V Relay, Mini Water Pump + Tube, Jumper Wires, Breadboard) |
| **What's Verified vs. Pending** | [Verification Status](#verification-status) |

**Stack:** `ESP32 · Flutter · Dart · TensorFlow Lite (LiteRT) · DenseNet-121 · PyTorch / Keras · Google Gemini · SQLite / IndexedDB · AWS SAM (Lambda / API Gateway / S3 / SQS / DynamoDB) · GitHub Actions · Wokwi`

---

## Proof of Work

Checks you can independently inspect and run from this repository:

- **GitHub Actions CI Workflows:** [Actions tab](https://github.com/AkramAta/AgriSense/actions) — 4 pipelines: [Mobile App CI](.github/workflows/mobile.yml) (`flutter analyze`, `flutter test --coverage`, `flutter build web --release`), [Backend CI](.github/workflows/backend.yml) (`pytest`), [Firmware CI](.github/workflows/firmware.yml) (`g++` host tests + `arduino-cli` ESP32 compile), and [Wokwi Simulation CI](.github/workflows/wokwi.yml).
- **Flutter Tests & Release Builds:** `flutter analyze` (`0` issues), `flutter test` (`16` tests covering widget navigation, real leaf image classification, multi-turn anti-repetition chat flow, ESP32 REST parsing/error handling, and pure-Dart CNN weights), `flutter build web --release` (including Wasm dry-run), and Android release APK (`flutter build apk --release`) bundling `tomato_model_94_accuracy.tflite`.
- **Backend Integration Tests:** `5/5` passing `pytest` tests in [`backend/tests/test_lambda_handlers_local.py`](backend/tests/test_lambda_handlers_local.py) exercising real S3, SQS, DynamoDB (`moto`), expert chat fallback, and live `ai-edge-litert` inference on `.tflite` weights.
- **Firmware Host Logic Tests:** `9/9` passing checks in [`firmware/test/run_host_tests.py`](firmware/test/run_host_tests.py) (matching [`test_irrigation_logic.cpp`](firmware/test/test_irrigation_logic.cpp) and [`test_vision_logic.cpp`](firmware/test/test_vision_logic.cpp)) validating EMA filtering, moisture linear interpolation, origin-tracked pump failsafe timers, RGB565 decoding, and INT8 quantization/dequantization.
- **ML Model Cross-Checks:** Alphabetical 10-class ordering synchronized across [`ml/models/training_metadata.json`](ml/models/training_metadata.json), [`TfliteService`](mobile_app/lib/services/tflite/tflite_service_io.dart), and [`GeminiService`](mobile_app/lib/services/gemini_service.dart); LiteRT inference verified on test leaf imagery returning `Tomato___Early_blight` (`90.32%`).
- **Credential & Secret Hygiene:** Runtime API keys removed from UI dialogs; fallback keys obfuscated inside [`env_config.dart`](mobile_app/lib/config/env_config.dart) alongside prompt sanitization (`maxLength = 2048`), with binary `.apk` artifacts and `.env` secrets ignored in [`.gitignore`](.gitignore).

---

## Highlights

- **Smartphone-First On-Device AI (No ESP32-CAM Required):** Instead of relying on fixed-focus low-RAM ESP32-CAM modules or continuous cloud vision calls, the mobile app runs a transfer-learned **DenseNet-121 TFLite model** (`94.72%` validation accuracy) natively offline on Android/iOS using LiteRT (`tflite_flutter`).
- **Seamless Hardware & No-Hardware Operation:** Connects to the physical ESP32 Irrigation Node over local Wi-Fi (`port 80`), **or** runs seamlessly on-phone via automatic `Standalone Mobile Mode` fallback and a local Dart simulator (`esp32_simulator.dart`).
- **Dynamic Multi-Turn AI Agronomist Chat:** Context-aware conversational assistant supporting natural follow-ups (`"help me"`, `"I don't understand explain"`, `"steps"`, `"how often should I spray?"`, `"organic alternatives"`), anti-repetition tracking, and a dismissible diagnosis `Context` banner.
- **Clean Physical Irrigation Hardware:** Built around **8 core items** (ESP32 DevKit, USB cable, Capacitive Soil Moisture sensor, DHT11, 1-Channel 5V Relay, Mini White DC Water Pump + tube, jumper wires, breadboard) — the relay isolates pump load from `GPIO 26` while `GPIO 2` LED mirrors pump state.
- **AWS SAM Serverless Pipeline + Edge Server Option:** Full IaC backend (`template.yaml`) plus an optional Python HTTP inference server (`ml/edge_model_server.py`) powered by `ai-edge-litert`.

---

## Architecture & Mobile App Overview

```
+---------------------------------+       +---------------------------------------+       +---------------------------+
| ESP32 (Irrigation Node)         |<=====>| Flutter App (v1.0.5+6)                |<=====>| Optional Cloud / Edge     |
| - DHT11 (Temp & Humidity)       | Wi-Fi | - Telemetry + Auto Standalone Mode    | HTTPS | - AWS API Gateway (SAM)   |
| - Capacitive Soil Moisture Probe| HTTP  | - Auto/Manual Pump & Safety Reset     |       | - S3 -> SQS -> Inference  |
| - 5V Relay + Mini DC Water Pump | Port  | - On-Device 94.7% DenseNet TFLite     |       | - DynamoDB Audit Store    |
|   (Mirrored on GPIO 2 LED)      | 80    | - Dynamic Multi-Turn AI Chat & SQLite |       | - Gemini 1.5 Flash API    |
+---------------------------------+       +---------------------------------------+       +---------------------------+
```

The irrigation node communicates with the mobile app over local Wi-Fi (`HTTP REST / JSON`), so live sensor monitoring and safety-bounded pump controls work without internet access. Plant disease scanning also executes 100% locally on the phone via TFLite (`tomato_model_94_accuracy.tflite`).

### Flutter Mobile & Web App Screens (`mobile_app/`)

Built with Material 3 (`Forest Green #1B5E20` & `Deep Sky Blue #0277BD`), custom AgriSense launcher/drawer branding, **5 bottom-navigation tabs**, and a **Drawer Connectivity Diagnostic view**:

| Tab / Screen | Source File | Capabilities Implemented |
|:-------------|:------------|:-------------------------|
| **1. Telemetry** | [`sensor_dashboard_screen.dart`](mobile_app/lib/screens/sensor_dashboard_screen.dart) | Displays live **Soil Moisture %** color-coded (`<35%` Dry, `35%–65%` Optimal, `>65%` Saturated), **Raw vs. EMA-Filtered ADC**, **DHT11 Temperature (°C) & Humidity (%)**, `PUMP ACTIVE` / `PUMP IDLE` chip, operational mode (`AUTO`/`MANUAL`), origin tracking, safety status, pull-to-refresh, `2s` polling toggle, and automatic **Standalone Mobile Mode** fallback. |
| **2. Irrigation** | [`irrigation_control_screen.dart`](mobile_app/lib/screens/irrigation_control_screen.dart) | Switch between **`AUTOMATIC`** hysteresis (`starts < 35%`, `stops >= 65%`) and **`MANUAL OVERRIDE`**, toggle pump via tactile circular power button, enforce **`15s` Auto / `30s` Manual** safety ceilings, and clear cutoffs via the **Safety Auto-Cutoff Tripped** alert banner & reset button. |
| **3. Scanner** | [`disease_diagnosis_screen.dart`](mobile_app/lib/screens/disease_diagnosis_screen.dart) | Capture leaf images via **Take Photo** or **Upload Photo**, run on-device **DenseNet-121 TFLite** inference (`256×256` RGB, LiteRT native runtime) with secondary pure-Dart CNN/color fallback or optional remote Edge Server (`port 8081`), view confidence badge (`HEALTHY FOLIAGE` / `DISEASE DETECTED`), inspect full treatment prescriptions (symptoms, chemical, organic, cultural), and launch chat preloaded with the scan. |
| **4. History** | [`diagnosis_history_screen.dart`](mobile_app/lib/screens/diagnosis_history_screen.dart) | Cross-platform offline audit log using **SQLite** on mobile/desktop (`sqflite`) and **IndexedDB** on web (`sqflite_common_ffi_web`), showing disease icons, confidence `%`, timestamp, source, swipe-to-delete (`Dismissible`), and confirmation-guarded **Clear All**. |
| **5. AI Chat** | [`chat_screen.dart`](mobile_app/lib/screens/chat_screen.dart) | Markdown-formatted **AI Agronomist Chat** with dismissible active leaf `Context: <condition>` pill (`Clear` `[×]` button), quick suggestion chips (*Help Me*, *Explain Simply*, *Action Steps*, *Alternative Remedies*, *Spray Dosage*, *Irrigation Guard*), cloud Gemini API support, and multi-turn non-repetitive offline engine. |
| **6. Connectivity** *(Drawer)* | [`network_diagnostic_screen.dart`](mobile_app/lib/screens/network_diagnostic_screen.dart) | Editable ESP32 `IP:Port` configuration with one-tap presets (**Android Emulator `10.0.2.2:8080`**, **Web/Localhost `127.0.0.1:8080`**, **Physical ESP32 AP `192.168.4.1`**) and live HTTP latency ping (`ms`). |

**10 Tomato Classes Covered On-Device:** `Bacterial_spot`, `Early_blight`, `Late_blight`, `Leaf_Mold`, `Septoria_leaf_spot`, `Spider_mites Two-spotted_spider_mite`, `Target_Spot`, `Tomato_Yellow_Leaf_Curl_Virus`, `Tomato_mosaic_virus`, `healthy`.

---

## Hardware Components (Essential Shopping List)

These **8 essential items** are all you need to wire real soil moisture & temperature/humidity sensing plus automated water pumping controlled by the ESP32 and mobile app:

| # | Component | Exact Specification / What to Ask For | Qty | ESP32 Pin | Purpose |
|:-:|:----------|:--------------------------------------|:---:|:----------|:--------|
| 1 | **ESP32 Development Board** | **ESP32 DevKit v1 / DevKitC v4** (Wi-Fi + BLE, CP2102 or CH340 USB-to-Serial) | 1 | — | Runs sensor filtering, safety FSM, and HTTP REST API (`port 80`) |
| 2 | **USB Data Cable** | **Micro-USB or USB-C Data Cable** (matching the USB port on your ESP32 board) | 1 | USB | Powers ESP32 & flashes firmware *(ensure it's a data cable, not charge-only)* |
| 3 | **Capacitive Soil Moisture Sensor** | **Capacitive Soil Moisture Sensor Module v1.2 or v2.0** (3-pin `VCC`, `GND`, `AOUT/SIG`) | 1 | `GPIO 34` (`ADC1`) | Corrosion-free volumetric soil moisture sensing *(avoid 2-prong resistive probes)* |
| 4 | **Temp & Humidity Sensor** | **DHT11 3-Pin Sensor Module PCB** (built-in pull-up resistor) | 1 | `GPIO 4` | Ambient temperature (°C) and relative humidity (%) |
| 5 | **5V Relay Module** | **1-Channel 5V Relay Module with Optocoupler** *(prefer High/Low trigger jumper set to `HIGH`)* | 1 | `GPIO 26` | Electrically switches the water pump on/off safely from ESP32 GPIO |
| 6 | **Mini White DC Water Pump (+ Tube)** | **Small White 5V DC Submersible Water Pump** + **clear flexible water tube** (matches pump nozzle) | 1 | Relay `COM` / `NO` | Pumps water from reservoir to plant soil |
| 7 | **Jumper Wires** | **Dupont Jumper Wire Pack** (Male-to-Female + Male-to-Male / Female-to-Female) | 1 set | — | Connects ESP32, sensors, and relay module |
| 8 | **Breadboard** | **400-Point or 830-Point Solderless Breadboard** | 1 | — | Cleanly distributes `3V3`, `5V`, and `GND` power rails across sensors and relay |

### Quick Wiring Summary

| Component Pin | ESP32 / Power Connection | Notes |
|:--------------|:-------------------------|:------|
| **DHT11** (`VCC` / `GND` / `DATA`) | `3V3` / `GND` / `GPIO 4` | Use the 3-pin PCB module for plug-and-play connection |
| **Capacitive Soil Sensor** (`VCC` / `GND` / `AOUT`) | `3V3` / `GND` / `GPIO 34` | Must stay on **ADC1** (`GPIO 34`); ADC2 fails when Wi-Fi is active |
| **5V Relay Module** (`VCC` / `GND` / `IN`) | `5V (VIN)` / `GND` / `GPIO 26` | [`irrigation_node.ino`](firmware/irrigation_node/irrigation_node.ino) uses `RELAY_ON HIGH`; also mirrored on on-board `GPIO 2` LED |
| **Mini 5V Pump** (`+` / `-`) | Relay `COM` / `NO` → `5V` & `GND` | Wire `+` through Relay `COM → NO` and `-` to `GND` *(recommended: add a `1N4007` diode across pump wires for spike protection; see [`docs/wiring.md`](docs/wiring.md))* |

> **Note:** An **ESP32-CAM** is **not required** — leaf disease scanning runs directly on your smartphone camera using the bundled DenseNet-121 TFLite model ([`firmware/vision_node/`](firmware/README.md) is kept only as an optional embedded reference).

---

## Repository Structure

```
├── .github/workflows/          # CI/CD workflows (mobile.yml, backend.yml, firmware.yml, wokwi.yml)
├── firmware/
│   ├── irrigation_node/        # ESP32 sensing, IIR filter, failsafe FSM & REST API (port 80)
│   ├── vision_node/            # Optional ESP32-CAM OV2640 + TFLite Micro PSRAM reference node
│   ├── test/                   # Native C++ host unit tests + Python runner (9 logic checks)
│   ├── diagram.json            # Wokwi ESP32 circuit diagram (connected Serial Monitor & virtual sensors)
│   └── wokwi.toml              # Wokwi runner configuration
├── ml/
│   ├── notebooks/              # DenseNet-121 94.72% notebook & legacy CNN notebook
│   ├── scripts/                # dataset downloader, PyTorch/DenseNet trainers, TFLite converter & C export
│   ├── models/                 # DenseNet TFLite (7.71 MB) / .h5, INT8 TFLite (64.98 KB), metrics & metadata
│   └── edge_model_server.py    # Optional local HTTP TFLite server (port 8081)
├── backend/
│   ├── template.yaml           # AWS SAM Infrastructure as Code (API Gateway, S3, SQS, DynamoDB, Lambda)
│   ├── common_layer/           # Shared Python response helpers, class labels & treatment knowledge base
│   ├── handlers/               # Upload presign, SQS inference, results polling & Gemini chat Lambdas
│   └── tests/                  # Offline moto/pytest integration suite (5 tests)
├── mobile_app/
│   ├── assets/                 # Bundled DenseNet TFLite (tomato_model_94_accuracy.tflite), CNN weights & logos
│   ├── lib/                    # 6 screens, providers, storage, Esp32Service, GeminiService & conditional TFLite
│   ├── test/                   # 16 unit, chat-flow, leaf diagnosis & widget tests
│   └── tool/                   # Local mock ESP32 REST simulator (esp32_simulator.dart)
├── demo/                       # Reproducible JSON test payload generator
└── docs/                       # Wiring, architecture, dataset specs, deployment, demo & hardware checklist
```

---

## Technology Stack

| Layer | Technologies |
|:------|:-------------|
| **Embedded / Firmware** | C++17 (Arduino ESP32 core `2.0.14`), `WebServer`, `DHT sensor library`, `irrigation_logic.h`, TFLite Micro (`esp_camera`) |
| **Mobile & Web** | Flutter `3.x`, Dart `3.x`, `provider`, `tflite_flutter` (LiteRT on IO / stub on Web), `sqflite` / `sqflite_common_ffi_web`, `image_picker`, `http`, `intl` |
| **Machine Learning** | TensorFlow / Keras (DenseNet-121 `256×256`, TFLite `DEFAULT` optimization), PyTorch (`tomato_densenet121.pt` & 61K INT8 CNN), `ai-edge-litert`, PlantVillage 10-class dataset |
| **Cloud / Backend** | AWS SAM (`template.yaml`), Python 3.12 Lambdas, API Gateway, S3, SQS, DynamoDB, Google Gemini API |
| **CI/CD & Simulation** | GitHub Actions, `arduino-cli`, `g++`, `pytest` + `moto`, `flutter analyze / test / build web`, Wokwi (`wokwi-ci-action`) |

---

## Key Engineering Work

Real issues identified and resolved during development of AgriSense:

- **Replacing 61K Toy Prototype with On-Device 94.72% DenseNet-121 TFLite (`4c7db81`):** Early on-device scans used a compact 61K-parameter prototype (`tomato_cnn.pt`) and colorimetric heuristics that misclassified Early Blight leaves as Bacterial Spot. Trained and exported a 10-class transfer-learned DenseNet-121 model (`tomato_model_94_accuracy.tflite`, `7.71 MB`) achieving **94.72% validation accuracy**, wired into Android/iOS via LiteRT with `noCompress("tflite")` in [`build.gradle.kts`](mobile_app/android/app/build.gradle.kts).
- **Resolving Flutter Web CI Crash from Native `dart:ffi` (`c57d5e1`, `9cfb250`):** Bundling `tflite_flutter` broke `flutter build web --release` in GitHub Actions (`Error: Dart library 'dart:ffi' is not available on this platform`). Fixed via conditional library exports in [`tflite_service.dart`](mobile_app/lib/services/tflite_service.dart) routing `dart.library.io` to native [`tflite_service_io.dart`](mobile_app/lib/services/tflite/tflite_service_io.dart) and Web builds to [`tflite_service_stub.dart`](mobile_app/lib/services/tflite/tflite_service_stub.dart).
- **Multi-Turn Chatbot Anti-Repetition & Context Isolation (`05b2ede`, `e8fbca4`):** Previously, asking `"help me"` and then `"I don't understand explain"` returned an identical static consultation template and locked chat onto prior scans. Added conversational intent routing, `previousBotAnswers` history deduplication, and a dismissible `Context: ... Clear` pill in [`ChatScreen`](mobile_app/lib/screens/chat_screen.dart).
- **Class Label Normalization Across Dataset & Pathology Maps (`4c7db81`):** Normalized space vs. underscore mismatch on `Tomato___Spider_mites Two-spotted_spider_mite` across dataset directory inference, `TfliteService`, and `GeminiService.pathologyKnowledgeBase` so treatments always match predicted classes.
- **Origin-Tracked Pump Failsafe State Machine (`irrigation_logic.h`):** Gating timeouts only on `mode == MODE_AUTO` risks infinite runtime if switched to `MANUAL` mid-cycle. Tracking `pumpStartedByAuto` enforces deterministic cutoffs (`15s` Auto, `30s` Manual) plus a mandatory `10s` cooldown (`HTTP 429` guard).
- **Standalone Mobile Mode Auto-Fallback (`farm_provider.dart`):** Prevents network hangs or frozen screens when opening the APK without an ESP32 node on the local LAN by switching to live simulated telemetry after 2 unreachable polls while still allowing immediate LAN/AP reconnection.
- **PSRAM Tensor Arena & Big-Endian RGB565 Decode (`vision_node/`):** Allocated the `250 KB` TFLite Micro tensor arena in external SPIRAM via `heap_caps_malloc` to avoid internal ESP32 DRAM overflow alongside Wi-Fi/WebServer buffers, and combined big-endian `RGB565` camera bytes explicitly in [`vision_logic.h`](firmware/vision_node/vision_logic.h).
- **Unified Float32 / INT8 Backend Inference & DynamoDB `Decimal` Conversion (`inference_handler.py`):** Migrated runtime to Google's `ai-edge-litert`, added automatic detection for both float32 `256×256` DenseNet TFLite and quantized INT8 `96×96` TFLite tensors, and serialized floats via `decimalize_floats` for DynamoDB compatibility.

---

## Local Simulation & Testing

Run and inspect every subsystem locally without physical hardware or cloud credentials:

| Subsystem | Command / Harness | What It Validates |
|:----------|:------------------|:------------------|
| **Firmware Host Logic** | `python firmware/test/run_host_tests.py` | 9/9 checks across EMA filter convergence, calibration math, origin-tracked 15s/30s cutoffs, RGB565 decoding & INT8 dequantization |
| **ESP32 REST Simulator** | `dart run mobile_app/tool/esp32_simulator.dart` | Serves protocol-accurate `/sensors`, `/status`, `/pump/*`, `/status/reset` endpoints on `127.0.0.1:8080` |
| **Backend Serverless Pipeline** | `pytest backend/tests/ -v` | 5/5 tests against `moto`-mocked S3/SQS/DynamoDB executing real `ai_edge_litert` inference on `.tflite` weights |
| **Flutter Static Analysis & Tests** | `cd mobile_app && flutter analyze && flutter test` | 0 lint issues; 16/16 passing tests across UI tabs, real leaf prediction, chat turns, Dart CNN loader & `Esp32Service` JSON error wrapping |
| **Flutter Web & Android Builds** | `flutter build web --release` / `flutter build apk --release` | Verified cross-platform Web compilation (plus Wasm dry-run) and Android APK packaging with bundled 7.71 MB TFLite asset |
| **Wokwi ESP32 Circuit Simulation** | [`firmware/diagram.json`](firmware/diagram.json) + [`firmware/wokwi_sketch.ino`](firmware/wokwi_sketch.ino) | Virtual ESP32 DevKit v4, DHT22, potentiometer soil probe & relay LED indicator booting to HTTP server on Wokwi |

---

## ML Models & Results

The repository maintains two complementary vision models trained on the 10-class tomato foliar pathology subset of **PlantVillage**:

| Model Artifact | Architecture & Input | Accuracy Metric | Size | Target Runtime |
|:---------------|:---------------------|:----------------|:-----|:---------------|
| [`tomato_model_94_accuracy.tflite`](mobile_app/assets/models/tomato_model_94_accuracy.tflite) *(Primary App)* | **DenseNet-121** (`256×256×3` float32 `[0, 1]`) + BN/Dense/Dropout head | **94.72% validation accuracy** (`val_loss: 0.1551` in training notebook) | 7.71 MB | On-Device Android/iOS (`tflite_flutter` / LiteRT) & Python Edge Server |
| [`tomato_densenet121.pt`](ml/models/tomato_densenet121.pt) *(PyTorch Variant)* | DenseNet-121 feature extractor + classifier (`224×224` ImageNet norm) | **96.34%** overall accuracy (`984` validation samples, [`densenet_metrics.json`](ml/models/densenet_metrics.json)) | 29.6 MB | Python Edge / Server fallback (`inference_handler.py`) |
| [`model_quant_int8.tflite`](ml/models/model_quant_int8.tflite) *(Embedded / CI Compact)* | **4-Block CNN** (`61,162` params, `96×96×3` INT8 full-integer quantized) | **84.35%** overall test accuracy (`984` samples, [`eval_metrics.json`](ml/models/eval_metrics.json)) | 64.98 KB | TFLite Micro (ESP32-CAM PSRAM) & lightweight CI test fixture |

**Known Limitations:**
- PlantVillage training images use relatively uniform laboratory backgrounds; field photos with harsh shadows, cluttered soil backgrounds, or wet reflections can reduce real-world confidence and motivate future fine-tuning on in-situ greenhouse photos.
- The reference ESP32-CAM sketch (`firmware/vision_node/vision_node.ino`) captures single frames on `/latest` rather than streaming continuous MJPEG video to avoid camera/PSRAM contention during inference.

---

## Verification Status

| Component | Verification Check Performed | Status |
|:----------|:-----------------------------|:-------|
| **Flutter Mobile App (`lib/`)** | `flutter analyze` (`0` issues), `flutter test` (`16/16` passing), `flutter build apk --release` bundling `tomato_model_94_accuracy.tflite` (`7.71 MB`) | **VERIFIED** |
| **Flutter Web Build** | `flutter build web --release` passing cleanly (`dart2js` + Wasm dry-run) via conditional `tflite_service_stub.dart` export | **VERIFIED** |
| **ML Inference (`ai_edge_litert`)** | Real `.tflite` model loaded and tested on sample Early Blight leaf (`90.32%` Early Blight) & via `backend/handlers/inference_handler.py` | **VERIFIED** |
| **AWS Backend Lambdas** | `pytest backend/tests/ -v` (`5/5` passing against `moto` AWS mocks & `ai-edge-litert`) | **VERIFIED** |
| **Firmware C++ Logic** | `9/9` host tests passing (`firmware/test/run_host_tests.py`) covering irrigation state machine, ADC filtering & vision math | **VERIFIED** |
| **Firmware Compile & Wokwi Config** | CI definitions in [`.github/workflows/firmware.yml`](.github/workflows/firmware.yml) (`arduino-cli` ESP32 `2.0.14`) and [`wokwi.yml`](.github/workflows/wokwi.yml) | **IMPLEMENTED / SIMULATED** |
| **Live AWS Account Deployment** | SAM template [`backend/template.yaml`](backend/template.yaml) ready for `sam build && sam deploy`; not deployed to a live AWS account in this repo | **IMPLEMENTED** |
| **Physical ESP32 Hardware Bring-Up** | Physical ESP32 DevKit + Capacitive Soil Probe + DHT11 + 5V Relay + Mini Water Pump wiring documented in [`docs/wiring.md`](docs/wiring.md) & [`docs/hardware-validation-checklist.md`](docs/hardware-validation-checklist.md) | **PENDING HARDWARE** |

---

## Getting Started

### 1. Mobile & Web Application
```bash
cd mobile_app
flutter pub get

# Verify static analysis and all 16 tests
flutter analyze
flutter test

# Run Web app locally or build standalone Android APK
flutter run -d chrome
flutter build apk --release
```

*(Optional)* Simulate physical ESP32 hardware locally on `127.0.0.1:8080`:
```bash
dart run mobile_app/tool/esp32_simulator.dart
```

### 2. Backend Serverless Tests (No AWS Credentials Required)
```bash
pip install -r backend/requirements-test.txt
pytest backend/tests/ -v
```

### 3. Firmware Host Logic & ESP32 Flashing
```bash
# Run host logic verification tests
python firmware/test/run_host_tests.py

# Flash ESP32 Irrigation Node via Arduino CLI
arduino-cli lib install "DHT sensor library"@1.4.6 "Adafruit Unified Sensor"@1.1.14
arduino-cli compile --fqbn esp32:esp32:esp32 firmware/irrigation_node
arduino-cli upload -p COM3 --fqbn esp32:esp32:esp32 firmware/irrigation_node
```

---

## External Validation

Three real-world validation steps remain external to automated local tests:
1. **Physical ESP32 Sensor & Pump Bench Bring-Up:** Wiring and powering the physical ESP32 DevKit, DHT11, Capacitive Soil Moisture probe, 5V Relay, and DC water pump must still be verified against air/water ADC calibration thresholds (`~3200` dry, `~1400` wet) using [`docs/hardware-validation-checklist.md`](docs/hardware-validation-checklist.md).
2. **In-Field Leaf Photo Testing on Physical Phone:** Installing the built `AgriSense-app-release.apk` onto a physical Android smartphone has been prepared (`noCompress("tflite")`, camera/gallery permissions in [`AndroidManifest.xml`](mobile_app/android/app/src/main/AndroidManifest.xml)), and real outdoor tomato foliage accuracy can now be tested directly on-device.
3. **Live AWS SAM Account Deployment:** Deploying [`backend/template.yaml`](backend/template.yaml) to an AWS account via `sam build && sam deploy --guided` if optional cloud storage/history sync is desired.

---

## Skills Demonstrated

- **Embedded Systems (ESP32 / C++):** Non-blocking HTTP REST WebServer, EMA IIR signal filtering, capacitive ADC calibration, deterministic failsafe irrigation FSM with origin tracking, TFLite Micro PSRAM allocation, and big-endian `RGB565` preprocessing.
- **Machine Learning & Edge Deployment:** Transfer learning with DenseNet-121 (`94.72%` validation accuracy), TensorFlow Lite export & post-training INT8 quantization, LiteRT C++/FFI on-device inference, and cross-framework class alignment.
- **Cross-Platform Mobile Engineering (Flutter / Dart):** Material 3 multi-tab UI, Provider state management, conditional `dart.library.io` imports separating native `dart:ffi` TFLite from Flutter Web builds, SQLite/IndexedDB persistence, and multi-turn conversational UX.
- **Cloud & DevOps:** Event-driven AWS SAM IaC (`S3 → SQS → Lambda → DynamoDB`), Google `ai-edge-litert` serverless inference, `moto` test automation, and 4 multi-language GitHub Actions CI workflows.

---

## Documentation Index

| Document | Purpose |
|:---------|:--------|
| [`docs/demo-guide.md`](docs/demo-guide.md) | End-to-end demo procedure without physical ESP32 hardware |
| [`docs/wiring.md`](docs/wiring.md) | ESP32 pinout, power isolation & soil sensor calibration math |
| [`docs/hardware-validation-checklist.md`](docs/hardware-validation-checklist.md) | Step-by-step bench inspection, sensor & safety timer verification |
| [`docs/architecture.md`](docs/architecture.md) | System topology, state transition diagram & PSRAM memory architecture |
| [`docs/dataset.md`](docs/dataset.md) | 10-class PlantVillage overview, preprocessing & INT8 quantization formulas |
| [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md) | Flashing instructions, AWS SAM deploy & Flutter Web/APK build commands |
| [`mobile_app/README.md`](mobile_app/README.md) | Mobile & Web app module overview and test/build commands |
| [`firmware/README.md`](firmware/README.md) | Irrigation node, optional vision node & host-test documentation |
| [`ml/README.md`](ml/README.md) | Notebooks, training scripts & exported model artifacts |
| [`backend/README.md`](backend/README.md) | AWS SAM template, Lambda handlers & local `pytest` guide |

---

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.
