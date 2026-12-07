# AgriSense Mobile & Web Application (`v1.0.5+6`)

Cross-platform Flutter client (Android, iOS, Desktop, and Web) featuring on-device deep-learning plant disease diagnosis, conversational AI agronomy, and smart ESP32 irrigation telemetry/control.

## Screens & Features

- **Telemetry (`SensorDashboardScreen`):** Live Soil Moisture percentage, Raw vs. EMA-Filtered ADC, DHT11 Temperature (°C) & Humidity (%), pump badge, operational mode, and automatic **Standalone Mobile Mode** fallback when hardware is disconnected.
- **Irrigation (`IrrigationControlScreen`):** Toggle `AUTOMATIC` vs. `MANUAL OVERRIDE`, command pump ON/OFF with `15s` Auto / `30s` Manual failsafe limits, and clear tripped cutoffs via **Reset Safety Trip**.
- **Scanner (`DiseaseDiagnosisScreen`):** Capture camera photos or upload gallery images for on-device **10-class DenseNet-121 TFLite inference (`94.72%` validation accuracy, [`tomato_model_94_accuracy.tflite`](assets/models/tomato_model_94_accuracy.tflite))** using LiteRT (`tflite_flutter` on IO platforms; conditional stub on Web), complete with symptoms and chemical/organic/cultural prescriptions.
- **History (`DiagnosisHistoryScreen`):** Local offline scan log backed by **SQLite** (mobile/desktop) and **IndexedDB** (Web), supporting swipe-to-delete and full history clearing.
- **AI Chat (`ChatScreen`):** Dynamic, non-repetitive **AI Agronomist Chat** with active diagnosis `Context` banner & **Clear** button, quick suggestion chips, Google Gemini API integration, and a built-in multi-turn offline agronomy engine.
- **Device Connectivity (`NetworkDiagnosticScreen`):** Quick IP presets (`10.0.2.2:8080`, `127.0.0.1:8080`, `192.168.4.1`) and HTTP latency testing.

## Development & Build Commands

```bash
# Install packages
flutter pub get

# Static analysis & tests (16 tests)
flutter analyze
flutter test --coverage

# Optional local hardware simulator (run from mobile_app/)
dart run tool/esp32_simulator.dart

# Production builds
flutter build web --release
flutter build apk --release
```
