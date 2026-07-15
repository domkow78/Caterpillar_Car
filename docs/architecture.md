# Architecture

## System Layers
The platform is divided into two processing layers:

### High-Level Computer
Suggested platform: Raspberry Pi 5

Responsibilities:
- Web interface
- Video streaming
- AI workloads
- Recording
- Mission management
- Data storage
- OTA updates

### Real-Time Controller
Suggested platforms:
- Raspberry Pi Pico 2 W
- ESP32

Responsibilities:
- Motor control
- Sensor acquisition
- Encoder processing
- Safety supervision
- Communication with Raspberry Pi
- Watchdog

## Software Modules
- Core
- Motion
- Power Management
- Camera
- Lighting
- Navigation
- Telemetry
- Diagnostics
- Mission Manager
- Web UI
- Settings
- OTA Update
