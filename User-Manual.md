## Installation

### Prerequisites

**Hardware Requirements:**
- Raspberry Pi 5 (recommended) or compatible Linux system
- USB serial connection
- Minimum 2GB RAM
- 1GB free disk space

**Software Requirements:**
- Python 3.8 or higher
- Modern web browser (Chrome/Firefox recommended)
- Internet connection (initial setup only)

### Step 1: Clone the Repository

```bash
cd ~
git clone https://github.com/JayDeeBot/timone-ground-station.git
cd timone-ground-station/TimoneGUI
```

### Step 2: Install Python Dependencies

```bash
# Install required Python packages
pip install -r requirements.txt
```

### Step 3: Download Frontend Vendor Libraries

TimoneGUI uses local copies of Bootstrap, Chart.js, and Leaflet for offline operation:

```bash
python3 tools/fetch_vendors.py
```

This downloads and configures:
- Bootstrap 5.3.0 (CSS + JS)
- Bootstrap Icons 1.7.2
- Chart.js 4.x (data visualization)

**Expected output:**
```
Project root: /home/user/timone-ground-station/TimoneGUI
Static dir  : /home/user/timone-ground-station/TimoneGUI/src/static
Vendor dir  : /home/user/timone-ground-station/TimoneGUI/src/static/vendor

→ bootstrap-5.3.0/css/bootstrap.min.css
→ bootstrap-5.3.0/js/bootstrap.bundle.min.js
...
Done.
```

### Step 4: Verify Installation

Check that the directory structure is correct:

```bash
ls -la src/static/vendor/
```

You should see:
- `bootstrap-5.3.0/`
- `bootstrap-icons-1.7.2/`
- `chart.js-4/`

---

## Configuration

### Ground Station GPS

On first use, configure your ground station location:

1. Navigate to the **Maps** tab
2. Click **Edit** in the Ground Station GPS panel
3. Enter your longitude and latitude (decimal degrees)
4. Click **Save**

This enables distance and bearing calculations to the rocket.

---

## Starting the System

### Quick Start (Web Interface Only)

For testing or simulation without hardware:

```bash
cd ~/timone-ground-station/TimoneGUI
python3 src/app.py
```

Open your browser to: **http://127.0.0.1:5000**

### Full System Start (with Hardware)

This starts the complete communication stack:

```bash
cd ~/timone-ground-station/TimoneGUI

# Terminal 1: Start communication stack
python3 tools/run_all.py

# Terminal 2: Start web application (or use launcher script)
python3 src/app.py
```

### Automated Launcher (Raspberry Pi)

For field deployment with automatic browser launch:

```bash
# Run launcher
./tools/launcher.sh
```

This script:
1. Starts the communication stack
2. Launches the Flask app
3. Opens Chromium browser in fullscreen
4. Navigates to the application

**Auto-start on boot:**

```bash
# 1. Make sure launcher.sh is executable
chmod 755 launcher.sh

# 2. Edit the crontab daemon
sudo crontab -e # This will open your crontab daemon at tmp/crontab.xxxxx/crontab

# Add in the following line:
@reboot sh /path/to/launcher.sh >/path/to/logs/cronlog 2>&1

# 3. Reboot your machine to test
sudo reboot
```

### Simulation Mode (No Hardware)

For development and testing without an ESP32:

```bash
# Terminal 1: Start simulator
python3 ~/git/timone-ground-station/TimoneGUI/tools/simulate_embedded.py \
  --flight-log ~/git/timone-ground-station/TimoneGUI/src/data/test_data/goanna_flight_log_remapped.txt \
  --rate-hz 5

# Terminal 2: Start web app
python3 src/app.py

# Terminal 3: Start communication stack (auto-detects simulator)
python3 tools/run_all.py
```
---

## Using the Interface

### Navigation

The interface has 6 main tabs:

1. **Status** - Real-time flight data, FSM state, continuity, battery
2. **Telemetry** - Current values dashboard
3. **Maps** - GPS tracking
4. **Logs** - Multi-channel log viewer
5. **Historical** - File browser for past logs
6. **Settings** - Radio configuration

### Status Tab

**Radio Status Panel:**
- Green indicators = connected and healthy
- Red indicators = disconnected or unhealthy
- Last heartbeat timestamp

**IBIS FSM Status:**
- Visual progress bar showing current state
- Rocket Voltage and Current
- Raw state - the encoded state value sent from IBIS

**Charge Continuity:**
- Real-time charts for drogue and main charge continuity
- 0 = not detonated, 1 = detonated
- Step charts for clear visual indication

**Battery Panel (Ground Station)[in development]:**
- Charging status
- Live voltage reading
- Battery percentage

**Flight Data Graphs:**
- **Fixed graphs** (always visible):
  - Velocity, Acceleration, Altitude (combined)
  - Acceleration & Velocity (comparison)
  - Voltage (IBIS battery monitoring)
  - Current (IBIS battery monitoring)
- **Add Graph button**: Create custom graphs
  - Select metrics: velocity, acceleration, altitude, temperature, pressure
  - Two charts per row (responsive layout)
  - Remove custom graphs with X button

### Telemetry Tab

Real-time telemetry values displayed as cards:

- **Altitude** (meters)
- **Velocity** (m/s)
- **Acceleration** (m/s²)
- **Temperature** (°C)
- **Pressure** (kPa)
- **GPS Location** (latitude, longitude)

Values update automatically as data streams in.

### Maps Tab

**Left Panel:**

1. **Satellite Maps**
   - Select from saved maps (dropdown)
   - Delete selected map (trash icon)
   - Upload new satellite images

2. **Ground Station GPS**
   - View/edit your ground station coordinates
   - Required for distance/bearing calculations

3. **Ground → Rocket Vector**
   - Distance (meters/kilometres)
   - Bearing (degrees and cardinal direction)
   - Calculated using great-circle formulas

4. **Rocket GPS**
   - Current rocket position
   - Longitude, latitude, altitude

**Right Panel:**
- Blue pulsing dot = ground station
- Red pulsing dot = rocket position
- Satellite imagery overlay

---

## GPS and Mapping

### Uploading Satellite Maps (Note: Satellite Images and Coordinates can be acquired using Google Earth Pro - Free Software)

1. Navigate to **Maps** tab
2. In the **Satellite Maps** panel, find the upload form
3. **Select image file**: Choose JPG, PNG, or WebP
4. **Optional name**: Give your map an ID (e.g., "Launch_Site_A")
5. **Enter coordinates**:
   - **Top Left**: longitude, latitude (e.g., `143.185,-30.665`)
   - **Bottom Right**: longitude, latitude (e.g., `143.197,-30.671`)
   - Format: `lon,lat` (comma-separated, decimal degrees)
6. Click **Upload & Save**

**Important Rules:**
- Top-left must be above and to the left of bottom-right
- Coordinates must be within geofenced regions:
  - Australia (112°E to 154°E, 44°S to 10°S)
  - Continental USA (125°W to 67°W, 24.5°N to 49.5°N)
  - Alaska (170°W to 129°W, 51°N to 72°N)
  - Hawaii (161°W to 154°W, 18.8°N to 22.4°N)

### Selecting a Map

Use the **Select Saved Map** drop-down to switch between uploaded maps. The selected map displays immediately with proper geo-referencing.

### Map Controls

- **Zoom**: Scroll wheel or +/- buttons
- **Pan**: Click and drag
- **Zoom to fit**: Automatically fits bounds when map loads

### Understanding the Markers

- **Blue pulsing dot**: Your ground station (set in Ground Station GPS panel)
- **Red pulsing dot**: Rocket's current position (from GPS telemetry)

### Distance and Bearing

The **Ground → Rocket** panel shows:

- **Distance**: Great-circle distance in meters or kilometres
- **Bearing**: Initial heading from ground station to rocket
  - Format: `137° (SE)` - degrees from north + cardinal direction

This helps with recovery operations and situational awareness.

---

## Radio Settings

### Accessing Radio Configuration

Navigate to **Settings** tab to configure both radio modules.

### LoRa 915/433 MHz Configuration

**Parameters:**

- **Bandwidth** (7.8 - 1625 kHz)
  - Lower = longer range, slower data rate
  - Higher = shorter range, faster data rate
  - Typical: 125 kHz

- **Coding Rate** (4/5, 4/6, 4/7, 4/8)
  - Higher = more error correction, longer airtime
  - Typical: 4/5 for good conditions

- **Spreading Factor** (5 - 12)
  - Higher = longer range, slower data rate
  - Lower = shorter range, faster data rate
  - Typical: 8 for balanced performance

**To update:**
1. Modify desired parameters
2. Click **Save LoRa Settings (915/433 MHz)**
3. Settings persist across restarts
4. ESP32 applies changes

## Log Management

### Log Panel Overview

The **Logs** tab contains 6 independent log panels:

1. **Status** - System messages
2. **LoRa Radio** - 915 MHz and 433 MHz combined
3. **Peripheral 1** - Reserved
4. **Peripheral 2** - Reserved
5. **Peripheral 3** - Reserved
6. **Peripheral 4** - Reserved

Each panel has:
- Real-time streaming display
- Auto-scroll (disables when you scroll up manually)
- **Export** button (download to .txt file)

### Exporting Logs

1. Click **Export** button on desired log panel
2. Browser opens save dialog
3. Default filename: `{panel_name}_logs.txt`
4. Plain text format, one entry per line

### Historical Tab

Browse past log files stored on the Raspberry Pi:

1. Navigate to **Historical** tab
2. Click folders to navigate directory structure
3. Click files to view in popup modal
4. **Parent directory** (..) to go back

---