## 1. End-to-End Testing: Flight Computer → GUI

**Status:** Integration with the ESP32 through our communication stack is mostly complete but requires full testing with an actual flight computer.

**What needs to be done:**
- Test with physical flight computer sending data through the radios (LoRa 915 MHz and 433 MHz)
- Verify data flows correctly: Flight Computer → Radio → ESP32 → Communicator → GUI
- Validate that all telemetry fields populate correctly in real-time
- Test range, signal quality, and failover between radios
- Confirm GPS tracking accuracy and map updates

---

## 2. Ground Station Power Information

**Status:** HTML is set up but requires wiring values from the ESP32 to the GUI.

**Current situation:**
- Battery panel exists in the Status tab with placeholders for voltage, current, and charging status
- `chartVoltage` and `chartCurrent` graphs are initialized but not receiving data
- Frontend IDs are ready: `#battery-volts`, `#battery-curr`

**What needs to be done:**
- ESP32 must be programmed to receive ground station power data (voltage, current, battery percentage, charging status)
- Once the struct format is available from the ESP32 team, we need to:
  - Update `communicator.py` to decode the power data struct
  - Create a new GUI listener script to receive and process this data
  - Wire the values into the Battery panel and graphs in `telemetry.js`

**Blocked by:** ESP32 firmware implementation for receiving ground station power information.

---

## 3. Receiving Peripheral Data

**Status:** Foundation exists but awaiting AIM Board firmware completion.

**Current situation:**
- `gui_peripherals.py` exists with basic structure
- Log panels for Peripheral 1-4 are created in the Logs tab
- `logs.js` has routing infrastructure in place

**What needs to be done:**
- **Await struct definitions:** The ESP32 is not yet programmed to receive peripheral data from the AIM Board. We need the wire struct format for each peripheral once the firmware is ready.
- **Update `gui_peripherals.py`:** Once we have the struct definitions, update the decoder and data processing logic to handle the incoming peripheral data.
- **Update `logs.js`:** Modify the log routing to properly process and render peripheral data from `gui_peripherals.py` into the correct log panels.

**Blocked by:** AIM Board firmware completion and peripheral struct specifications.

---

## 4. Peripherals API and Configuration System

**Status:** Not started - dependent on completion of item #3.

**Purpose:** Create a flexible system for handling diverse peripheral data without modifying core GUI code for each new sensor configuration.

**What needs to be done:**
- Design a **YAML configuration file** for peripherals that specifies:
  - Which data fields should be received from each peripheral
  - How to display that data (telemetry cards, graphs, indicators)
  - Whether notifications or alerts are needed for certain values
- Create a **JavaScript library** that reads the configuration and dynamically:
  - Creates telemetry cards in the Telemetry tab
  - Generates graphs for specified fields
  - Sets up alert thresholds and notifications
- Integrate this system with the existing telemetry SSE stream

**Example use case:** Configure Peripheral 1 to display chamber pressure with a graph and alert threshold, without writing custom JavaScript for each mission profile.

**Blocked by:** Item #3 (peripheral data reception) must be complete first.

---

## Summary

All four items represent integration points with hardware that is still under development. The GUI framework is ready to receive and display this data once the ESP32 firmware and AIM Board peripherals are complete.