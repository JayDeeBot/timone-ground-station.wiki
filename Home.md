# TimoneGUI - Ground Station Control System

![TimoneGUI Banner](https://img.shields.io/badge/TimoneGUI-Ground%20Station-blue)

## Overview

**TimoneGUI** is a comprehensive web-based ground station control system designed for real-time rocket telemetry monitoring, tracking, and data visualization. Built with Flask and modern web technologies, it provides mission-critical functionality for launch operations, flight monitoring, and post-flight analysis.

## Key Features

### 📡 **Dual Radio Communication**
- **LoRa 915 MHz** - Long-range primary telemetry link with SNR monitoring
- **433 MHz Radio** - Backup communication channel with redundant data paths
- Real-time RSSI and signal quality indicators
- Configurable radio parameters (bandwidth, coding rate, spreading factor)

### 🗺️ **GPS Tracking & Mapping**
- Interactive Leaflet-based satellite map overlay
- Real-time rocket position tracking with animated markers
- Ground station GPS configuration
- Distance and bearing calculations (ground→rocket vector)
- Support for custom satellite map uploads with geofencing (Australia/USA)

### 📊 **Live Telemetry Visualization**
- **Flight Data Graphs**: Velocity, acceleration, altitude tracking
- **Continuity Monitoring**: Drogue and main parachute charge status
- **Battery Monitoring**: Real-time voltage and current measurements
- **Environmental Data**: Barometric pressure, temperature, altitude
- Drag-and-drop graph customization
- Persistent graph layout preferences

### 🚀 **Flight State Management**
- IBIS FSM (Finite State Machine) status tracking
- Visual state progression: INIT → READY → ARMED → LAUNCHED → LANDED
- Real-time state updates with progress indicators

### 📝 **Multi-Channel Logging System**
- **6 Independent Log Panels**:
  - Ground Station logs
  - LoRa Radio (915 & 433 MHz combined)
  - Peripheral 1-4 (sensors, barometer, current monitoring)
- Real-time log streaming via Server-Sent Events (SSE)
- Local storage persistence (up to 5000 entries per channel)
- Export logs to text files

### 💾 **Data Management**
- Historical flight log browser with file explorer
- Telemetry data export capabilities
- Persistent radio settings storage
- Map configuration and management

### 📱 **Progressive Web App (PWA)**
- Offline-first architecture with service worker
- Installable on desktop and mobile devices
- Optimized for field use with limited connectivity
- Responsive design for various screen sizes

## Technology Stack

### Backend
- **Flask** - Python web framework
- **pySerial** - Serial communication with embedded devices
- **ZeroMQ (ZMQ)** - High-performance messaging for inter-process communication

### Frontend
- **Bootstrap 5.3** - Responsive UI framework
- **Chart.js 4** - Real-time data visualization
- **Leaflet 1.7** - Interactive mapping
- **Bootstrap Icons** - Comprehensive icon library

### Communication Architecture
- Binary framed protocol (0x7E/0x7F delimiters)
- Wire-format structs for efficient data transmission
- Server-Sent Events (SSE) for real-time updates
- RESTful API endpoints for data ingestion

## System Architecture

```
┌─────────────────────────────────────────────────────┐
│                   Web Browser                        │
│            (TimoneGUI Frontend - PWA)                │
└──────────────────┬──────────────────────────────────┘
                   │ HTTP/SSE
┌──────────────────▼──────────────────────────────────┐
│              Flask Application                       │
│         (src/app.py - Web Server)                    │
│  • REST API endpoints                                │
│  • SSE streams (logs, telemetry)                     │
│  • Static file serving                               │
└──────────────────┬──────────────────────────────────┘
                   │ HTTP POST
┌──────────────────▼──────────────────────────────────┐
│           GUI Listener Scripts                       │
│  • gui_lora_915.py    (LoRa telemetry)              │
│  • gui_radio_433.py   (433 MHz radio)               │
│  • gui_peripherals.py (sensors/baro/current)        │
│  • gui_status.py      (system status)               │
└──────────────────┬──────────────────────────────────┘
                   │ ZMQ SUB
┌──────────────────▼──────────────────────────────────┐
│          Communicator Daemon                         │
│       (tools/communicator.py)                        │
│  • ZMQ PUB bus (topic-based fanout)                 │
│  • ZMQ REP server (command/control)                 │
│  • Binary protocol framing                          │
│  • Wire struct decoding                             │
└──────────────────┬──────────────────────────────────┘
                   │ Serial
┌──────────────────▼──────────────────────────────────┐
│           Embedded Device (ESP32)                    │
│  • LoRa 915 MHz radio module                        │
│  • 433 MHz radio module                             │
│  • Barometer sensor                                 │
│  • Current/voltage sensor                           │
│  • Onboard FSM controller                           │
└─────────────────────────────────────────────────────┘
```

## Use Cases

### Launch Operations
- Pre-launch system checks and continuity verification
- Real-time flight monitoring with multi-parameter visualization
- GPS tracking on satellite imagery
- Backup communication monitoring

### Post-Flight Analysis
- Historical log review and playback
- Telemetry data export for external analysis
- Flight profile visualization

### Field Deployment
- Offline-capable PWA for remote locations
- Mobile-friendly interface for tablet/phone operation
- Battery status monitoring for extended operations

## Quick Start

```bash
# 1. Install dependencies
pip install flask pyserial pyzmq requests

# 2. Fetch vendor assets (Bootstrap, Chart.js, Leaflet)
python tools/fetch_vendors.py

# 3. Start the web application
python src/app.py

# 4. Open browser to http://127.0.0.1:5000

# Optional: Start communication stack (if hardware connected)
python tools/run_all.py
```

## Project Structure

```
TimoneGUI/
├── src/
│   ├── app.py              # Main Flask application
│   ├── static/             # Frontend assets
│   │   ├── css/            # Stylesheets
│   │   ├── js/             # JavaScript modules
│   │   ├── vendor/         # Third-party libraries
│   │   └── images/         # Static images
│   ├── templates/          # Jinja2 HTML templates
│   └── data/               # Runtime data (logs, settings)
├── tools/
│   ├── communicator.py     # Serial↔ZMQ bridge daemon
│   ├── gui_*.py            # GUI listener scripts
│   ├── run_all.py          # Multi-process launcher
│   └── simulate_embedded.py # Device simulator for testing
└── README.md
```

## Browser Support

- Chrome/Edge 90+ (recommended)
- Firefox 88+
- Safari 14+
- Mobile browsers (iOS Safari, Chrome Mobile)

## Hardware Compatibility

- **Primary**: Raspberry Pi 5 (tested platform)
- **Embedded Device**: ESP32-based flight computer
- **Radio Modules**: 
  - LoRa 915 MHz (SX127x chipset)
  - 433 MHz transceiver

## License

This project is part of the Timone rocket ground station system. See LICENSE for details.

## Getting Help

- **User Manual**: Comprehensive installation and usage guide
- **Developer Guide**: Architecture and development documentation
- **Further Work**: Known issues and planned features

---

**Status**: Active Development | **Version**: 1.0 | **Platform**: Linux/Raspberry Pi