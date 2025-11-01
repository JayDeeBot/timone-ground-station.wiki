## 1. End-to-End Testing: Flight Computer → GUI

### Status
🟡 **In Progress** - Communication stack mostly complete, pending hardware validation

### Description
The communication architecture (Flight Computer → Radio → ESP32 → Communicator → GUI) is implemented but requires comprehensive testing with actual flight hardware transmitting live telemetry through the radio modules.

### Current State
- Binary framed protocol implemented and tested in simulation
- Wire struct decoders functional for all payload types
- ZMQ pub/sub messaging architecture operational
- GUI listeners processing and displaying simulated data correctly

### Remaining Work

**Hardware Integration Testing:**
1. Connect physical flight computer with LoRa 915 MHz module
2. Connect physical flight computer with 433 MHz backup radio
3. Verify ESP32 correctly receives and frames data from both radios
4. Confirm RSSI/SNR values are accurately reported
5. Test under various signal conditions (distance, obstacles, interference)

**Protocol Validation:**
- Verify wire struct formats match flight computer firmware exactly
- Confirm byte ordering (little-endian) across all platforms
- Validate checksum/CRC if implemented in flight computer
- Test packet loss recovery and retransmission logic

**Performance Testing:**
- Measure end-to-end latency (flight computer → GUI display)
- Verify packet throughput under high data rate conditions
- Test dual-radio redundancy and failover behavior
- Confirm system stability over extended runtime (8+ hours)

**Field Testing Requirements:**
- Static ground test with flight computer powered on
- Range testing at incremental distances (100m, 500m, 1km, 5km+)
- Pre-launch integration test with full mission profile
- Post-flight data validation against onboard logs

### Dependencies
- Flight computer firmware finalized
- Radio module installation and antenna configuration complete
- ESP32 peripheral manager code stable

### Acceptance Criteria
- [ ] Clean telemetry reception at 5+ km line of sight
- [ ] Both radios functional with automatic failover
- [ ] No data corruption or frame synchronization errors
- [ ] GPS tracking accurate within 10 meters
- [ ] All telemetry fields populate correctly in real-time

---

## 2. Ground Station Power Monitoring

### Status
🔴 **Blocked** - Awaiting ESP32 firmware implementation

### Description
Display ground station battery status (Raspberry Pi power supply monitoring) to ensure adequate power for mission duration. The GUI framework is ready but requires the ESP32 to collect and transmit this data.

### Current State
- HTML placeholders exist in the Status tab (Battery panel)
- Chart.js voltage/current graphs initialized (`chartVoltage`, `chartCurrent`)
- Frontend IDs ready: `#battery-volts`, `#battery-curr`
- `telemetry.js` has hooks for `updateVoltageCurrent()` function

### Remaining Work

**ESP32 Firmware Development:**
1. Implement ADC reading for Raspberry Pi power supply voltage
2. Implement current sensor integration (INA219 or similar)
3. Calculate battery percentage based on voltage curve (LiPo/Lead-acid)
4. Add charging status detection (GPIO input from charge controller)
5. Create `WireGroundPower_t` struct:
   ```c
   typedef struct {
       uint8_t  version;
       uint32_t timestamp_ms;
       float    voltage_v;        // Supply voltage
       float    current_a;        // Current draw
       uint8_t  battery_percent;  // 0-100%
       uint8_t  charging_status;  // 0=discharging, 1=charging, 2=charged
       uint16_t reserved;
   } __attribute__((packed)) WireGroundPower_t;
   ```

**Protocol Integration:**
1. Define new peripheral ID (e.g., `PERIPHERAL_ID_GROUND_POWER = 0x05`)
2. Update `communicator.py` decoder to handle `WireGroundPower_t`
3. Add ZMQ topic `ground_power` for pub/sub distribution
4. Create `gui_ground_power.py` listener script

**GUI Integration:**
1. Update `telemetry.js` to subscribe to ground power SSE stream
2. Wire voltage/current values to Battery panel text fields
3. Populate voltage/current charts with time-series data
4. Add visual indicators:
   - Green = charging / fully charged
   - Yellow = discharging, >30% remaining
   - Red = low battery warning (<20%)
5. Implement low battery notifications (browser notification API)

### Dependencies
- ESP32 access to Raspberry Pi power bus (hardware connection)
- Selection and installation of current sensor
- Definition of ground station power supply type (LiPo, lead-acid, mains)

### Acceptance Criteria
- [ ] Real-time voltage and current display in Battery panel
- [ ] Charging status indicator (charging/discharging/full)
- [ ] Battery percentage calculation accurate to ±5%
- [ ] Low battery warning at configurable threshold
- [ ] Historical voltage/current graphs functional

---

## 3. Peripheral Data Reception and Processing

### Status
🔴 **Blocked** - Awaiting AIM Board firmware and struct definitions

### Description
Receive and display telemetry from the AIM Board peripherals (Peripheral 1-4). These are external sensor modules connected to the ESP32 that provide mission-specific data (e.g., chamber pressure, thrust, temperature arrays, custom instrumentation).

### Current State
- `gui_peripherals.py` exists with basic structure
- Log panels created in GUI (Peripheral 1-4 in Logs tab)
- `logs.js` routes `[Peripherals]` messages to appropriate panels
- ZMQ topics ready: `periph1`, `periph2`, `periph3`, `periph4`

### Remaining Work

**Firmware Struct Definition (AIM Board Team):**

Provide wire format structs for each peripheral, for example:

```c
// Example: Peripheral 1 - Pressure sensor array
typedef struct {
    uint8_t  version;
    uint32_t timestamp_ms;
    float    pressure_1_psi;
    float    pressure_2_psi;
    float    pressure_3_psi;
    float    pressure_4_psi;
    uint8_t  sensor_status;  // Bitmask: bit 0-3 for sensors 1-4
} __attribute__((packed)) WirePeripheral1_t;

// Repeat for Peripheral 2, 3, 4 with their specific fields
```

**Decoder Implementation (`communicator.py`):**
1. Add struct sizes and versions to protocol constants
2. Implement `decode_wire_peripheral_N()` functions
3. Map peripheral IDs to ZMQ topics:
   - `PERIPHERAL_EXTERNAL_1 (0x10)` → topic `periph1`
   - `PERIPHERAL_EXTERNAL_2 (0x11)` → topic `periph2`
   - `PERIPHERAL_EXTERNAL_3 (0x12)` → topic `periph3`
   - Additional if needed

**GUI Listener Updates (`gui_peripherals.py`):**
1. Subscribe to all peripheral topics (`periph1` through `periph4`)
2. Parse decoded JSON payloads
3. Format log messages:
   ```
   [Peripheral 1] P1=250.3 psi P2=248.7 psi P3=251.1 psi P4=249.5 psi (Status:OK)
   ```
4. POST formatted messages to `/api/logs/push` with appropriate origin tag
5. Extract numeric fields for telemetry push (if applicable)

**Frontend Routing (`logs.js`):**
1. Update `_routeIncomingLine()` regex patterns for peripheral messages
2. Map `[Peripheral N]` or `[PERIPH_N]` patterns to correct log panel
3. Add origin tags to distinguish between peripherals in same panel
4. Test with simulated peripheral data

**Testing:**
1. Update `simulate_embedded.py` to generate sample peripheral packets
2. Create test data representing realistic sensor values
3. Verify end-to-end: simulation → communicator → listener → GUI
4. Validate log routing and formatting

### Dependencies
- AIM Board firmware completion with peripheral sensor integration
- Peripheral wire struct specifications from hardware team
- Sensor calibration data and value ranges

### Acceptance Criteria
- [ ] All 4 peripheral channels receive and display data
- [ ] Log messages correctly formatted and routed
- [ ] Sensor values update at expected rate (1-10 Hz)
- [ ] Sensor status/health indicators visible
- [ ] No cross-talk between peripheral channels

---

## 4. Peripherals API and Configuration System

### Status
🔴 **Not Started** - Dependent on completion of item #3

### Description
Create a flexible, configuration-driven system for handling diverse peripheral data streams. This allows mission-specific customization without modifying core GUI code, enabling different sensor suites for different rockets/missions.

### Vision

Each peripheral can be configured via YAML to specify:
- Which telemetry fields to extract
- How to display those fields (graphs, cards, indicators)
- Alert thresholds and notification rules
- Data logging and export settings

### Proposed Architecture

**Configuration File (`peripherals_config.yaml`):**

```yaml
peripherals:
  peripheral_1:
    name: "Chamber Pressure Array"
    enabled: true
    fields:
      - name: "pressure_1"
        display_name: "Chamber Pressure 1"
        unit: "psi"
        telemetry_card: true          # Show in Telemetry tab
        graph: true                   # Create auto-graph
        graph_settings:
          y_axis_min: 0
          y_axis_max: 300
          alert_threshold: 280        # Warning at 280 psi
        
      - name: "pressure_2"
        display_name: "Chamber Pressure 2"
        unit: "psi"
        telemetry_card: true
        graph: true
        graph_settings:
          y_axis_min: 0
          y_axis_max: 300
          alert_threshold: 280
    
    alerts:
      - condition: "pressure_1 > 280 OR pressure_2 > 280"
        severity: "warning"
        message: "Chamber pressure approaching maximum"
        notification: true            # Browser notification
        
      - condition: "sensor_status != 0xFF"
        severity: "error"
        message: "Sensor failure detected"
        notification: true

  peripheral_2:
    name: "Thrust Vector Control"
    enabled: true
    fields:
      - name: "servo_angle_1"
        display_name: "TVC Servo 1 Angle"
        unit: "degrees"
        telemetry_card: true
        graph: true
        graph_settings:
          y_axis_min: -15
          y_axis_max: 15
      
      - name: "servo_angle_2"
        display_name: "TVC Servo 2 Angle"
        unit: "degrees"
        telemetry_card: true
        graph: true

  peripheral_3:
    name: "Temperature Array"
    enabled: false                    # Not used this mission
    fields: []

  peripheral_4:
    name: "Reserved"
    enabled: false
    fields: []
```

**Backend API (`src/peripherals_api.py`):**

```python
from flask import Blueprint, jsonify
import yaml

peripherals_bp = Blueprint('peripherals', __name__)

@peripherals_bp.route('/api/peripherals/config', methods=['GET'])
def get_config():
    """Serve peripheral configuration to frontend"""
    with open('peripherals_config.yaml', 'r') as f:
        config = yaml.safe_load(f)
    return jsonify(config)

@peripherals_bp.route('/api/peripherals/<int:periph_id>/data', methods=['GET'])
def get_peripheral_data(periph_id):
    """Retrieve latest data for specific peripheral"""
    # Query from time-series storage or in-memory cache
    pass
```

**Frontend Library (`peripherals_manager.js`):**

```javascript
class PeripheralsManager {
    constructor() {
        this.config = null;
        this.charts = new Map();
        this.telemetryCards = new Map();
    }

    async loadConfig() {
        const resp = await fetch('/api/peripherals/config');
        this.config = await resp.json();
        this.initializePeripherals();
    }

    initializePeripherals() {
        for (const [id, periph] of Object.entries(this.config.peripherals)) {
            if (!periph.enabled) continue;
            
            // Create telemetry cards
            for (const field of periph.fields) {
                if (field.telemetry_card) {
                    this.createTelemetryCard(periph.name, field);
                }
                
                // Create graphs
                if (field.graph) {
                    this.createGraph(periph.name, field);
                }
            }
            
            // Setup alert listeners
            this.setupAlerts(periph.alerts);
        }
    }

    handleData(peripheralId, data) {
        const config = this.config.peripherals[`peripheral_${peripheralId}`];
        
        // Update telemetry cards
        for (const field of config.fields) {
            const value = data[field.name];
            if (field.telemetry_card) {
                this.updateTelemetryCard(field.name, value);
            }
            if (field.graph) {
                this.updateGraph(field.name, value);
            }
        }
        
        // Check alerts
        this.evaluateAlerts(config.alerts, data);
    }

    evaluateAlerts(alerts, data) {
        for (const alert of alerts) {
            if (this.evaluateCondition(alert.condition, data)) {
                this.triggerAlert(alert);
            }
        }
    }

    triggerAlert(alert) {
        // Browser notification
        if (alert.notification && Notification.permission === "granted") {
            new Notification(alert.severity.toUpperCase(), {
                body: alert.message,
                icon: '/static/images/rocket.png'
            });
        }
        
        // Visual indicator in GUI
        this.showAlertBanner(alert);
        
        // Log to console/logs tab
        console.warn(`[ALERT] ${alert.message}`);
    }
}

// Initialize on page load
const peripheralsManager = new PeripheralsManager();
peripheralsManager.loadConfig();
```

**Integration with Telemetry SSE Stream:**

Update `telemetry.js` to route peripheral data through the manager:

```javascript
// In telemetry SSE handler
if (data.peripheral_id >= 0x10 && data.peripheral_id <= 0x13) {
    const peripheralNum = data.peripheral_id - 0x10 + 1;
    window.peripheralsManager.handleData(peripheralNum, data);
}
```

### Implementation Steps

**Phase 1: Configuration Schema**
1. Define YAML schema with validation rules
2. Create example configurations for common sensor types
3. Implement config loader in Flask backend
4. Add config validation and error reporting

**Phase 2: Frontend Framework**
1. Implement `PeripheralsManager` class
2. Create dynamic telemetry card generator
3. Create dynamic graph generator (integrate with existing Chart.js setup)
4. Add alert evaluation engine

**Phase 3: Integration**
1. Wire `gui_peripherals.py` to push peripheral data to new SSE stream
2. Connect telemetry SSE handler to PeripheralsManager
3. Add UI for config editing (Settings tab section)
4. Implement config hot-reload (no restart required)

**Phase 4: Advanced Features**
1. Data logging: Export peripheral data to CSV/JSON
2. Custom units and conversions (PSI ↔ bar, °F ↔ °C)
3. Derived fields (e.g., `thrust = pressure * area`)
4. Multi-peripheral correlation (e.g., compare pressure sensors)
5. Historical playback with peripheral data overlay

### Dependencies
- Item #3 (Peripheral data reception) must be complete
- Python YAML library: `pip install pyyaml`
- Decision on alert severity levels and actions
- UI/UX design for dynamic peripheral displays

### Acceptance Criteria
- [ ] YAML config successfully loads and validates
- [ ] Peripheral fields auto-generate telemetry cards
- [ ] Peripheral fields auto-generate graphs
- [ ] Alert conditions evaluate correctly
- [ ] Browser notifications trigger on alerts
- [ ] Config changes apply without GUI restart
- [ ] Different configs tested for different mission profiles

---

## Summary and Priorities

| Item | Status | Priority | Estimated Effort | Blocking Items |
|------|--------|----------|------------------|----------------|
| 1. End-to-End Testing | 🟡 In Progress | **HIGH** | 2-3 weeks | Flight computer firmware |
| 2. Ground Station Power | 🔴 Blocked | **MEDIUM** | 1 week | ESP32 firmware |
| 3. Peripheral Data | 🔴 Blocked | **HIGH** | 1-2 weeks | AIM Board structs |
| 4. Peripherals API | 🔴 Not Started | **LOW** | 2-3 weeks | Item #3 complete |

### Recommended Order of Completion
1. **End-to-End Testing** (immediate, critical for flight readiness)
2. **Peripheral Data Reception** (high value, enables mission customization)
3. **Ground Station Power Monitoring** (quality of life, operational safety)
4. **Peripherals API** (polish, enables future scalability)

---

**Last Updated:** January 2025  
**Next Review:** After flight computer integration testing