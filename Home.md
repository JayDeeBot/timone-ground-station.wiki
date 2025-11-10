# TimoneGUI - Ground Station Control System

![TimoneGUI Banner](https://img.shields.io/badge/TimoneGUI-Ground%20Station-blue)

## Overview

**TimoneGUI** is a comprehensive web-based ground station control system designed for real-time rocket telemetry monitoring, tracking, and data visualisation. Built with Flask and modern web technologies, it provides mission-critical functionality for launch operations, flight monitoring, and post-flight analysis.

## Key Features

### 📡 **Dual Radio Communication**
- **LoRa 915 MHz** - Long-range primary telemetry link with SNR monitoring
- **LoRa 433 MHz** - Backup communication channel
- Real-time RSSI and signal quality indicators
- Configurable radio parameters (bandwidth, coding rate, spreading factor)

### 🗺️ **GPS Tracking & Mapping**
- Real-time rocket position tracking with animated markers
- Ground station GPS configuration
- Distance and bearing calculations (ground→rocket vector)
- Support for custom satellite map uploads with geo-fencing (Australia/USA)

### 📊 **Live Telemetry Visualisation**
- **Flight Data Graphs**: Velocity, acceleration, altitude tracking
- **Continuity Monitoring**: Drogue and main parachute charge status
- **Battery Monitoring**: Real-time voltage and current measurements
- **Environmental Data**: Barometric pressure, temperature, altitude
- Persistent graph layout preferences

### 🚀 **Flight State Management**
- IBIS FSM status tracking
- Real-time state updates with progress indicators

### 📝 **Multi-Channel Logging System**
- **6 Independent Log Panels**:
  - Rocket Status logs (Including Barometer, Voltage & Current)
  - LoRa Radio (915 & 433 MHz combined)
  - Peripheral 1-4 (placeholders until peripherals are added)
- Real-time log streaming
- Export logs to text files

### 💾 **Data Management**
- Historical flight log browser with file explorer
- Persistent radio settings storage
- Map configuration and management

## Technology Stack

### Backend
- **Flask** - Python web framework
- **pySerial** - Serial communication with embedded devices
- **ZeroMQ (ZMQ)** - High-performance messaging for inter-process communication

### Frontend
- **Bootstrap 5.3** - Responsive UI framework
- **Chart.js 4** - Real-time data visualisation
- **Bootstrap Icons** - Comprehensive icon library

### Communication Architecture
- Binary framed protocol (0xAA and 0x55 delimiters)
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
│  • gui_peripherals.py (Aim Board Peripherals)        │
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
│           Embedded Device (ESP32)                   │
└─────────────────────────────────────────────────────┘
```

## Use Cases

### Launch Operations
- Real-time flight monitoring with multi-parameter visualisation
- GPS tracking on satellite imagery
- Backup communication monitoring

### Post-Flight Analysis
- Historical log review and playback
- Flight profile visualisation

### Field Deployment
- Offline-capable for remote locations
- Battery status monitoring for extended operations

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
- Firefox 88+S

## Hardware Compatibility

- **Primary**: Raspberry Pi 5 (tested platform)