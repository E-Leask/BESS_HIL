# BESS Rack Controller and Hardware-in-the-Loop Simulator Curriculum (v2)

An 8-week engineering syllabus and implementation guide for designing, building, and verifying a multi-pack Battery Energy Storage System (BESS) rack controller and automated Hardware-in-the-Loop (HIL) simulator.

---

## 1. Executive Program Overview and Architecture

Utility-scale Battery Energy Storage Systems (BESS) require robust embedded firmware to manage battery module telemetry, enforce safety interlocks across high-voltage contactors, dynamically derate power limits, and interface with grid-level Energy Management Systems (EMS). This 8-week curriculum provides a structured, benchtop-accessible development pathway to engineer an authentic multi-pack BESS rack controller and automated HIL verification platform.

### Physical Architecture and Node Topology

The system operates across three primary physical nodes interconnected by a Controller Area Network (CAN) bus operating at 500 kbps:

1. **Node 1: Multi-Pack Battery Plant Simulator (ESP32)**
   * Simulates three series-connected 16S1P Lithium Iron Phosphate ($LiFePO_4$) battery modules forming a 48S1P rack.
   * Runs a real-time discrete-time physics loop at 100 Hz ($\Delta t = 10\text{ ms}$) implementing a 1st-Order Thevenin Equivalent Circuit Model (ECM), Coulomb counting, and lumped thermal dynamics.
   * Interfaces to a 3.3V CAN transceiver (SN65HVD230) at the left physical endpoint of the bus with a $120\ \Omega$ termination resistor enabled.
   * Receives closed-loop auxiliary contact feedback from Node 2 relays via GPIO 18, 19, and 21 configured with internal pull-ups (`INPUT_PULLUP`).
   * Provides an out-of-band USB-UART control plane (115200 baud) connected to the test host for automated fault injection and microsecond-level hardware edge timestamping.

2. **Node 2: Master BMS and Rack Controller (ESP32)**
   * Executes deterministic safety interlocks, contactor sequencing, dynamic power derating, and fault isolation algorithms.
   * Drives three relay channels representing Main Negative (GPIO 25), Pre-charge (GPIO 26), and Main Positive (GPIO 27) contactors.
   * Connects as a middle tap on the CAN bus via an SN65HVD230 transceiver with its onboard $120\ \Omega$ resistor disabled to prevent bus over-termination.

3. **Node 3: Energy Management System (EMS) and Test Host (Debian Linux VM)**
   * Interfaces to the CAN bus via a USB-to-CAN adapter (CANable flashed with candleLight firmware) recognized natively by the Linux `gs_usb` driver as `can0`.
   * Houses the right physical endpoint of the bus with its $120\ \Omega$ termination jumper enabled.
   * Runs a C++ telemetry daemon utilizing Linux `AF_CAN` raw sockets, translating real-time CAN telemetry to SunSpec-compliant Modbus TCP registers on port 502.
   * Executes automated regression test suites using Python `pytest`, commanding Node 1 over `/dev/ttyUSB0` while verifying bus frames and contactor timing on `can0`.

---

## 2. Module 1 (Weeks 1–2): Physical CAN Bus Bring-Up and Plant Simulation

### Core Engineering Concepts

The CAN bus provides differential serial communication over a twisted pair (CAN High and CAN Low), providing high common-mode noise rejection in environments with switching power inverters. Communication is governed by an 11-bit identifier arbitration scheme where lower numeric values take priority on the bus without non-destructive bit collision.

Proper bus termination is critical: two $120\ \Omega$ resistors placed at the extreme physical endpoints yield an equivalent parallel resistance:

$$R_{\text{term}} = \frac{120 \cdot 120}{120 + 120} = 60\ \Omega$$

### Battery Modeling Physics

The 48S1P rack is modeled as three series-connected 16S1P LFP modules with intentional manufacturing variations:
* **Module 1 (Nominal):** $100.0\text{ Ah}$ capacity ($100\%\text{ SoH}$), $R_0 = 12.0\text{ m}\Omega$ ($0.75\text{ m}\Omega/\text{cell}$).
* **Module 2 (Slightly Aged):** $96.5\text{ Ah}$ capacity ($96.5\%\text{ SoH}$), $R_0 = 14.4\text{ m}\Omega$.
* **Module 3 (Bottleneck / Weak):** $93.0\text{ Ah}$ capacity ($93.0\%\text{ SoH}$), $R_0 = 17.6\text{ m}\Omega$.

The rack's nominal operating voltage is:

$$V_{\text{rack,nom}} = 48 \times 3.2\text{ V} = 153.6\text{ V}$$

The operating voltage limits range from $120.0\text{ V}$ ($2.50\text{ V/cell}$ cutoff) to $175.2\text{ V}$ ($3.65\text{ V/cell}$ over-voltage threshold).

State of Charge (SoC) tracking is computed via Coulomb counting:

$$SoC(t + \Delta t) = SoC(t) - \frac{I_{\text{rack}}(t) \cdot \Delta t}{3600 \cdot Q_{\text{aged}}} \times 100\%$$

Each module evaluates its terminal voltage using a 1st-Order Thevenin Equivalent Circuit Model:

$$V_{\text{mod}}(t) = OCV(SoC) - I_{\text{rack}}(t) \cdot R_0(T) - V_{RC}(t)$$

$$V_{RC}(t + \Delta t) = V_{RC}(t) + \left( \frac{I_{\text{rack}}(t)}{C_1} - \frac{V_{RC}(t)}{R_1 C_1} \right) \Delta t$$

### Module Milestones and Deliverables
* Complete physical wiring of Node 1, Node 2, and Node 3 on twisted-pair cabling with verified $60\ \Omega$ unpowered bus resistance.
* Establish persistent Linux SocketCAN interface `can0` at 500 kbps using `systemd-networkd`.
* Author a formal CAN Database (`.dbc`) defining module telemetry frames, signal start bits, bit lengths, scaling factors, and offsets.
* Verify periodic transmission (10 ms to 100 ms) of pack voltage, cell minimum/maximum voltages, and module temperatures using `candump can0`.

---

## 3. Module 2 (Weeks 3–4): Master BMS Pre-Charge Sequencer and Dynamic Derating

### Contactor Sequencing and Pre-Charge Dynamics

Energizing an uncharged capacitive DC bus directly across a high-voltage battery pack causes massive inrush currents capable of welding contactors and destroying DC link capacitors. The Master BMS must enforce a multi-step pre-charge state machine:

1. **State: OPEN / STANDBY**
   * Main Negative, Pre-charge, and Main Positive contactor coils remain de-energized.
   * Measured DC bus voltage sits at $0\text{ V}$.

2. **State: PRE-CHARGING**
   * Close Main Negative contactor (GPIO 25 asserted).
   * Close Pre-charge contactor (GPIO 26 asserted).
   * Current flows from the battery rack through pre-charge resistor $R_{\text{pre}} = 50\ \Omega$ into DC bus capacitance $C_{\text{bus}} = 4.7\text{ mF}$.
   * The system evaluates the RC exponential rise with time constant $\tau = R_{\text{pre}} \cdot C_{\text{bus}} = 50\ \Omega \times 0.0047\text{ F} = 235\text{ ms}$, charging according to $V_{\text{bus}}(t) = V_{\text{rack}} \cdot (1 - e^{-t / \tau})$.

3. **State: RUN / CLOSED**
   * Once bus voltage satisfies $V_{\text{bus}} \ge 0.95 \cdot V_{\text{rack}}$ (approximately $3\tau \approx 705\text{ ms}$), assert Main Positive contactor (GPIO 27).
   * De-energize Pre-charge contactor (GPIO 26) after a $50\text{ ms}$ overlap to prevent thermal overload on the pre-charge resistor.

4. **State: FAULT TRIP**
   * If any cell breaches voltage ($< 2.50\text{ V}$ or $> 3.65\text{ V}$), temperature ($> 60^\circ\text{C}$), or if CAN heartbeat times out ($> 100\text{ ms}$), immediately drop all contactor coils.

### Closed-Loop Auxiliary Contact Feedback

Rather than assuming contactors close based solely on GPIO output commands, dry contacts from the relay module are routed back to Node 1:
* Relay 1 (Main Negative NO) connects to Node 1 GPIO 18.
* Relay 2 (Pre-charge NO) connects to Node 1 GPIO 19.
* Relay 3 (Main Positive NO) connects to Node 1 GPIO 21.
* Relay Common terminals (COM1, COM2, COM3) connect strictly to digital Ground (GND).

Node 1 monitors these pins using edge-triggered hardware interrupts, registering actual mechanical movement ($0 = \text{Closed}$, $1 = \text{Open}$) and enforcing physics rules accordingly.

### Dynamic Current Derating (CCL and DCL)

Because Module 3 has higher internal resistance ($17.6\text{ m}\Omega$) and lower capacity ($93.0\text{ Ah}$), it will hit voltage cutoffs before Modules 1 and 2. Node 2 continuously computes rack Charge Current Limits (CCL) and Discharge Current Limits (DCL):

$$DCL = \min_{i \in \{1,2,3\}} \left( \frac{V_{\text{mod},i} - V_{\text{mod,cutoff,min}}}{R_{0,i}} \right)$$

$$CCL = \min_{i \in \{1,2,3\}} \left( \frac{V_{\text{mod,cutoff,max}} - V_{\text{mod},i}}{R_{0,i}} \right)$$

### Module Milestones and Deliverables
* Implement deterministic contactor state machine firmware on Node 2.
* Couple physical relay dry contacts back to Node 1 for closed-loop bus voltage ramp generation.
* Generate state transition diagrams and capture oscilloscope or logic analyzer traces of the pre-charge sequence.
* Validate that CCL/DCL derating ramps smoothly to zero as simulated cells approach threshold boundaries.

---

## 4. Module 3 (Weeks 5–6): EMS Gateway, Modbus TCP, and SunSpec Modeling

### System Architecture and SocketCAN Daemon

Commercial energy storage systems expose telemetry to supervisory SCADA platforms and site controllers via Modbus TCP. On Node 3 (Debian VM), an embedded C++ service interfaces directly with Linux network sockets using the `AF_CAN` protocol family.

The daemon reads frames from `can0`, decodes payload byte arrays using the DBC signal specification, and continuously updates an internal memory structure representing rack health and state.

### SunSpec Information Model Mapping

Telemetry parameters are mapped to standardized 16-bit holding registers served over Modbus TCP on standard port 502:

| Register Address | Parameter Description | Engineering Units / Scaling | Register Format |
| :--- | :--- | :--- | :--- |
| **40001** | Rack DC Bus Voltage | $0.1\text{ V}$ ($1536 = 153.6\text{ V}$) | 16-bit Unsigned Int |
| **40002** | Rack Shunt Current | $0.1\text{ A}$ (Signed, positive = discharge) | 16-bit Signed Int |
| **40003** | Rack State of Charge | $0.1\%$ ($600 = 60.0\%$) | 16-bit Unsigned Int |
| **40004** | Charge Current Limit (CCL) | $1.0\text{ A}$ | 16-bit Unsigned Int |
| **40005** | Discharge Current Limit (DCL) | $1.0\text{ A}$ | 16-bit Unsigned Int |
| **40006** | Contactor State Word | Bitmask: Bit 0 = Main-, Bit 1 = Pre, Bit 2 = Main+ | 16-bit Bitfield |
| **40007** | Rack Alarm / Fault Code | Bitmask: Bit 0 = OV, Bit 1 = UV, Bit 2 = OT, Bit 3 = Timeout | 16-bit Bitfield |

### Persistent Network Configuration

Automatic interface configuration is managed through `/etc/systemd/network/80-can.network`:

```ini
[Match]
Name=can0

[CAN]
BitRate=500K
RestartSec=100ms
```

### Module Milestones and Deliverables
* Deploy compiled C++ SocketCAN daemon on Debian VM.
* Verify native Modbus TCP serving on port 502 using standard diagnostic clients (`modpoll` or `pymodbus`).
* Demonstrate bidirectionality by accepting external active power setpoints over Modbus and transmitting corresponding CAN setpoint frames back to Node 2.

---

## 5. Module 4 (Weeks 7–8): Automated HIL Regression Testing and Verification

### Out-of-Band HIL Test Infrastructure

Commercial testing rigor demands automated, repeatable regression testing without manual physical interference. An out-of-band communication channel is established over Node 1's native USB-UART serial interface (`/dev/ttyUSB0` at 115200 baud).

The test harness sends structured JSON commands to manipulate the simulated battery physics:
* `{"cmd": "reset"}`: Restores nominal cell voltages, temperatures, and contactor models.
* `{"cmd": "set_load", "current_a": 120.0}`: Imposes high discharge current on the rack model.
* `{"cmd": "inject_fault", "pack": 2, "type": "OVERVOLTAGE", "cell_v": 4.35}`: Forces cell over-voltage.
* `{"cmd": "inject_fault", "pack": 1, "type": "OVERTEMP", "temp_c": 68.0}`: Triggers thermal fault.
* `{"cmd": "drop_can", "pack": 3, "duration_ms": 500}`: Silences module CAN frames to test heartbeat loss.
* `{"cmd": "override_aux", "pin": "MAIN_POS", "stuck": true}`: Tests contactor weld detection.

### Python pytest Test Architecture

A comprehensive `pytest` suite running on Node 3 orchestrates test execution:
1. Commands fault injection over `/dev/ttyUSB0` at microsecond timestamp $t_0$.
2. Sniffs `can0` via `python-can` for the emergency `FAULT_CRITICAL` frame transmitted by Node 2 at $t_1$.
3. Reads auxiliary contact transition edge timestamps streamed back from Node 1 at $t_{\text{hw}}$.
4. Asserts that safety-critical response latencies meet strict budgets: $(t_1 - t_0) < 30\text{ ms}$ for firmware status broadcasting, and $(t_{\text{hw}} - t_0) < 50\text{ ms}$ for physical contactor release.

### Module Milestones and Portfolio Deliverables
* Complete automated execution of all test cases in `test_hil_bess_rack.py` with zero failures.
* Publish a clean, documented public repository containing:
  * Formal DBC database file.
  * Node 1 plant model firmware and Node 2 controller firmware.
  * C++ Linux SocketCAN daemon and Modbus TCP server.
  * Automated `pytest` test suite and timing verification logs.
  * Logic analyzer captures demonstrating CAN arbitration and contactor edge response times.
