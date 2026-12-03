# BESS Controller and HIL Simulator Printout Homework Worksheets (v2)

Benchtop laboratory homework worksheets, calculation reviews, pinout connection tables, and physical verification sign-off checklists for the 8-week Multi-Pack BESS Controller and Hardware-in-the-Loop Simulator curriculum.

---

## Homework Worksheet: Module 1 (Weeks 1–2)

### Physical CAN Bus Bring-Up and Multi-Pack Plant Simulation

* **Student / Engineer Name:** __________________________________________________
* **Date:** ______________________________
* **Bench Workstation ID:** ______________________________
* **Hardware Verified:** Node 1 (ESP32 Pack Simulator), Node 3 (Debian VM with CANable)

---

### Section A: Physical Layer and Battery Physics Calculations

#### 1. Bus Impedance and Termination
The physical CAN bus uses two $120\ \Omega$ termination resistors placed at the extreme physical endpoints of the bus line.

**1.1. Parallel Equivalent Resistance Calculation**  
Calculate the theoretical parallel equivalent resistance between CAN-H and CAN-L across the termination network:

$$R_{\text{term}} = \frac{R_1 \cdot R_2}{R_1 + R_2} = \frac{120 \cdot 120}{120 + 120}$$

* **Calculated Theoretical Value:** ____________________ $\Omega$

**1.2. Physical Bench Measurement**  
Measure the unpowered resistance between CAN-H and CAN-L on your physical bus using a digital multimeter:
* **Measured Resistance:** ____________________ $\Omega$
* **Tolerance Assessment:** Permissible range is $58.0\ \Omega$ to $62.0\ \Omega$. (Pass / Fail): [  ]

**1.3. Transceiver Configuration Verification**  
Inspect each physical board to confirm proper termination settings:
* **Node 1 (ESP32 Transceiver - Left Endpoint):** Termination Enabled? (Yes / No): ____________________
* **Node 2 (ESP32 Transceiver - Middle Tap):** Onboard $120\ \Omega$ Resistor Disabled / Desoldered? (Yes / No): ____________________
* **Node 3 (CANable Adapter - Right Endpoint):** Termination Jumper Enabled? (Yes / No): ____________________

---

#### 2. Battery Rack Voltage and Parameter Calculations
The simulated rack incorporates three series-connected 16S1P Lithium Iron Phosphate ($LiFePO_4$) modules forming a 48S1P rack.

**2.1. Nominal Module and Rack Voltage**  
Assuming a nominal cell potential of $3.20\text{ V}$:
* **Nominal Module Voltage:** $16 \times 3.20\text{ V} =$ ____________________ V
* **Nominal Rack Voltage:** $48 \times 3.20\text{ V} =$ ____________________ V

**2.2. Operating Voltage Thresholds**  
Using cell cutoff limits of $2.50\text{ V}$ (minimum discharge) and $3.65\text{ V}$ (maximum charge):
* **Minimum Rack Discharge Cutoff:** $48 \times 2.50\text{ V} =$ ____________________ V
* **Maximum Rack Charge Cutoff:** $48 \times 3.65\text{ V} =$ ____________________ V

**2.3. State of Charge Tracking Equation**  
Write the discrete-time Coulomb counting formula executed in the Node 1 real-time physics loop:

$$SoC(t + \Delta t) = SoC(t) - \frac{I_{\text{rack}}(t) \cdot \Delta t}{3600 \cdot Q_{\text{aged}}} \times 100\%$$

* **Student Verification:** __________________________________________________

---

### Section B: Node 1 Hardware Connection Map

Complete the pinout and wiring verification table for the Node 1 plant simulator:

| Microcontroller Pin | Transceiver Pin | Interconnect Description | Continuity Check |
| :--- | :--- | :--- | :--- |
| **ESP32 GPIO 5** | TXD (or CTX) | CAN Controller Transmit Data | Verified [  ] |
| **ESP32 GPIO 4** | RXD (or CRX) | CAN Controller Receive Data | Verified [  ] |
| **ESP32 3.3V** | VCC | Transceiver Positive Supply Rail | Verified [  ] |
| **ESP32 GND** | GND | Common Reference Ground | Verified [  ] |
| **Transceiver Rs** | GND | Slope Control (Pull to GND for High Speed) | Verified [  ] |
| **Transceiver CAN-H** | CAN Bus Wire 1 | Differential High Line (Twisted Pair) | Verified [  ] |
| **Transceiver CAN-L** | CAN Bus Wire 2 | Differential Low Line (Twisted Pair) | Verified [  ] |

---

### Section C: Laboratory Bring-Up Checklist and Sign-Off

* [  ] Common ground continuity verified between Node 1, Node 2, and CANable screw terminal.
* [  ] CANable adapter passed into Debian Linux VM with verified USB Vendor and Product ID (`1d50:606f`).
* [  ] Network interface configured and initialized at 500 kbps:
  ```bash
  sudo ip link set can0 type can bitrate 500000 restart-ms 100
  sudo ip link set up can0
  ```
* [  ] Executed `candump can0` and observed periodic telemetry frames from Modules 1, 2, and 3.
* [  ] Attached printout or captured log segment showing active CAN frames:

**Captured CAN Frame Sample:**
```text
can0  0x101   [8]  00 00 00 00 00 00 00 00
can0  0x102   [8]  00 00 00 00 00 00 00 00
```

* **Laboratory Instructor / Peer Sign-Off:** __________________________________________________
* **Result:** Pass [  ] / Incomplete [  ]

---

## Homework Worksheet: Module 2 (Weeks 3–4)

### Master BMS Pre-Charge Sequencer and Dynamic Derating

* **Student / Engineer Name:** __________________________________________________
* **Date:** ______________________________
* **Bench Workstation ID:** ______________________________
* **Hardware Verified:** Node 2 (Master BMS ESP32), Relay Module, Node 1 Aux Feedback

---

### Section A: Pre-Charge Physics and Derating Analysis

#### 1. Inrush Suppression and Pre-Charge Time Constant
To protect the main contactors from catastrophic inrush current, the pre-charge resistor limits current while charging the DC bus capacitor.
* Pre-charge Resistor Value ($R_{\text{pre}}$): $50\ \Omega$
* Inverter Bus Capacitance ($C_{\text{bus}}$): $4.7\text{ mF}$ ($0.0047\text{ F}$)

**1.1. RC Time Constant Calculation**  
Calculate the pre-charge circuit time constant ($\tau$):

$$\tau = R_{\text{pre}} \cdot C_{\text{bus}} = 50\ \Omega \times 0.0047\text{ F}$$

* **Calculated Time Constant ($\tau$):** ____________________ ms

**1.2. Pre-Charge Wait Duration**  
Calculate the theoretical duration required for the bus capacitor to reach $95\%$ of pack voltage ($t \approx 3\tau$):

$$t_{95\\%} = 3 \cdot \tau$$

* **Calculated Duration ($t_{95\\%}$):** ____________________ ms

**1.3. Contactor Interlock Condition**  
What voltage threshold condition must Node 2 verify over CAN telemetry before energizing the Main Positive contactor?
* **Interlock Threshold Condition:** $V_{\text{bus}} \ge$ ____________________ $\times\ V_{\text{rack}}$

---

#### 2. Weakest-Link Module Analysis
The 48S1P rack incorporates three modules with intentional manufacturing variations:
* Module 1: $100.0\text{ Ah}$, $R_0 = 12.0\text{ m}\Omega$
* Module 2: $96.5\text{ Ah}$, $R_0 = 14.4\text{ m}\Omega$
* Module 3: $93.0\text{ Ah}$, $R_0 = 17.6\text{ m}\Omega$

**2.1. String Usable Capacity Limit**  
Explain why the usable capacity of the entire series string is strictly limited to $93.0\text{ Ah}$:  
__________________________________________________________________________________  
__________________________________________________________________________________

**2.2. Ohmic Voltage Drop Comparison**  
Under a high discharge current transient of $150\text{ A}$, calculate the instantaneous ohmic drop ($I \cdot R_0$) for Module 1 versus Module 3:
* **Module 1 Voltage Sag:** $150\text{ A} \times 0.0120\ \Omega =$ ____________________ V
* **Module 3 Voltage Sag:** $150\text{ A} \times 0.0176\ \Omega =$ ____________________ V

---

### Section B: Contactor Sequencing and Auxiliary Contact Map

Complete the contactor state table and auxiliary feedback mapping:

| System State | Main Negative (GPIO 25) | Pre-charge (GPIO 26) | Main Positive (GPIO 27) | Expected Bus Voltage ($V_{\text{bus}}$) |
| :--- | :--- | :--- | :--- | :--- |
| **OPEN / STANDBY** | OPEN | OPEN | OPEN | $0\text{ V}$ |
| **PRE-CHARGING** | CLOSED | CLOSED | OPEN | Exponential Ramp ($0\text{ V} \to 0.95\,V_{\text{pack}}$) |
| **RUN / CLOSED** | CLOSED | OPEN | CLOSED | $V_{\text{pack}}$ |
| **FAULT TRIP** | OPEN | OPEN | OPEN | Decaying to $0\text{ V}$ |

Verify the closed-loop auxiliary contact wiring into Node 1:

| Contactor Function | Driving Pin (Node 2) | Relay Channel | Dry Contact Connections | Node 1 Sensing Pin |
| :--- | :--- | :--- | :--- | :--- |
| **Main Negative** | GPIO 25 | Relay 1 | NO1 $\to$ GPIO 18, COM1 $\to$ GND | GPIO 18 (`INPUT_PULLUP`) |
| **Pre-charge** | GPIO 26 | Relay 2 | NO2 $\to$ GPIO 19, COM2 $\to$ GND | GPIO 19 (`INPUT_PULLUP`) |
| **Main Positive** | GPIO 27 | Relay 3 | NO3 $\to$ GPIO 21, COM3 $\to$ GND | GPIO 21 (`INPUT_PULLUP`) |

*Critical Safety Rule:* Verify with a multimeter that relay COM terminals have zero continuity to the 5V power supply rail before connecting to Node 1 GPIO pins.

---

### Section C: Laboratory Bench Verification and Sign-Off

* [  ] Multimeter check confirms zero electrical continuity between relay COM terminals and 5V.
* [  ] Node 2 firmware flashed with pre-charge state machine.
* [  ] Node 1 firmware flashed with closed-loop voltage ramp generator coupled to GPIO 18, 19, and 21.
* [  ] Contactor firing sequence verified: Main Negative Closed $\to$ Pre-charge Closed $\to$ Bus Voltage Ramp $\to$ Main Positive Closed $\to$ Pre-charge Opened.
* [  ] Record measured physical contactor response times:
  * **Main Negative Pull-In Time:** ____________________ ms
  * **Pre-charge Pull-In Time:** ____________________ ms
  * **Main Positive Pull-In Time:** ____________________ ms

* **Laboratory Instructor / Peer Sign-Off:** __________________________________________________
* **Result:** Pass [  ] / Incomplete [  ]

---

## Homework Worksheet: Module 3 (Weeks 5–6)

### EMS Gateway, Modbus TCP, and SunSpec Information Modeling

* **Student / Engineer Name:** __________________________________________________
* **Date:** ______________________________
* **Bench Workstation ID:** ______________________________
* **Hardware Verified:** Node 3 (Debian Linux VM with SocketCAN and SunSpec Modbus TCP)

---

### Section A: Linux SocketCAN and Network Configuration

#### 1. systemd-networkd Automation
Complete the system network configuration file `/etc/systemd/network/80-can.network` to enable automatic CAN initialization at boot:

```ini
[Match]
Name=________________________

[CAN]
BitRate=_____________________
RestartSec=__________________
```

#### 2. Linux SocketCAN Architecture
1. State the socket domain family and type used in the C++ telemetry daemon:
   * **Socket Domain:** `AF_CAN` (or `PF_CAN`)
   * **Socket Type:** `SOCK_RAW`
   * **Protocol:** `CAN_RAW`

2. Explain why native SocketCAN is preferred over proprietary user-space serial drivers for industrial BESS applications:  
   __________________________________________________________________________________  
   __________________________________________________________________________________

---

### Section B: SunSpec Modbus Register Table

Complete the SunSpec storage information register mapping table for TCP Port 502:

| Modbus Register | Parameter Description | Engineering Scaling | Raw Register Range | Source CAN Message ID |
| :--- | :--- | :--- | :--- | :--- |
| **40001** | Rack DC Bus Voltage | $0.1\text{ V/LSB}$ | $0\text{ to }2000$ ($0.0\text{–}200.0\text{ V}$) | `0x________` |
| **40002** | Rack Shunt Current | $0.1\text{ A/LSB}$ | $-5000\text{ to }+5000$ (Signed) | `0x________` |
| **40003** | Rack State of Charge | $0.1\text{ \%/LSB}$ | $0\text{ to }1000$ ($0.0\text{–}100.0\%$) | `0x________` |
| **40004** | Charge Current Limit | $1.0\text{ A/LSB}$ | $0\text{ to }250\text{ A}$ | `0x________` |
| **40005** | Discharge Current Limit | $1.0\text{ A/LSB}$ | $0\text{ to }250\text{ A}$ | `0x________` |
| **40006** | Contactor State Word | Bitmask | Bit 0: Main-, Bit 1: Pre, Bit 2: Main+ | Node 1 Aux Contacts |
| **40007** | Master Alarm Status | Bitmask | Bit 0: OV, Bit 1: UV, Bit 2: OT, Bit 3: Timeout | `0x________` |

---

### Section C: Modbus TCP Client Polling Verification and Sign-Off

* [  ] Service enabled: `sudo systemctl enable --now systemd-networkd`.
* [  ] C++ SocketCAN daemon compiled against `libmodbus` and executed without socket binding errors.
* [  ] Verified active listening on TCP port 502 (`ss -tulpn | grep 502`).
* [  ] Executed CLI query from host machine using `modpoll`:
  ```bash
  modpoll -m tcp -p 502 -r 40001 -c 7 127.0.0.1
  ```
* [  ] Record polled telemetry values from live bus:
  * **Register 40001 (DC Voltage):** ____________________ V
  * **Register 40002 (Shunt Current):** ____________________ A
  * **Register 40003 (State of Charge):** ____________________ %
  * **Register 40006 (Contactor Bitfield):** `0x________`

* **Laboratory Instructor / Peer Sign-Off:** __________________________________________________
* **Result:** Pass [  ] / Incomplete [  ]

---

## Homework Worksheet: Module 4 (Weeks 7–8)

### Automated HIL Regression Testing and Verification

* **Student / Engineer Name:** __________________________________________________
* **Date:** ______________________________
* **Bench Workstation ID:** ______________________________
* **Hardware Verified:** Automated `pytest` Runner, Out-of-Band Serial Control, End-to-End Latency

---

### Section A: Out-of-Band Control and Safety Latency Budgets

#### 1. Out-of-Band Architecture
1. What physical interface carries test automation commands between the Debian VM and Node 1?
   * **Interface:** Native USB-UART (`/dev/ttyUSB0`) operating at $115200\text{ baud}$.
2. Why is test traffic strictly prohibited from being transmitted directly over the primary CAN bus?  
   __________________________________________________________________________________  
   __________________________________________________________________________________

---

#### 2. Latency Budget Analysis
During an automated over-voltage fault scenario:
* At timestamp $t_0$, the `pytest` runner injects:  
  `{"cmd": "inject_fault", "pack": 2, "type": "OVERVOLTAGE", "cell_v": 4.35}`
* Node 1 updates its simulated cell voltage and broadcasts the fault CAN frame.
* Node 2 detects the fault, de-asserts GPIO 25 and 27, and transmits a `FAULT_CRITICAL` status frame at timestamp $t_1$.
* Node 1's hardware interrupt captures the physical opening of the relay contacts at timestamp $t_{\text{hw}}$.

**2.1. Maximum Firmware Response Budget**  
State the required maximum firmware trip latency budget from fault injection ($t_0$) to `FAULT_CRITICAL` frame transmission ($t_1$):
* **Firmware Latency Budget ($t_1 - t_0$):** $\le$ ____________________ ms (Target: $< 30\text{ ms}$)

**2.2. Maximum Mechanical Release Budget**  
State the required maximum hardware release latency budget from fault injection ($t_0$) to physical auxiliary contact opening ($t_{\text{hw}}$):
* **Hardware Release Budget ($t_{\text{hw}} - t_0$):** $\le$ ____________________ ms (Target: $< 50\text{ ms}$)

**2.3. Benchtop Measured Latencies**  
Record your benchtop measured latency values captured during automated fault testing:
* **Measured Firmware Response Latency ($t_1 - t_0$):** ____________________ ms
* **Measured Mechanical Release Latency ($t_{\text{hw}} - t_0$):** ____________________ ms

---

### Section B: Automated HIL Test Suite Matrix

Complete the test verification matrix for your automated `pytest` suite:

| Test ID | Injected Command via Serial | Trigger Condition | Expected CAN / Hardware Response | Test Pass Criteria |
| :--- | :--- | :--- | :--- | :--- |
| **TC-HIL-01** | `{"cmd": "reset"}` | Nominal startup | Pre-charge sequence executes in order; contactors close. | $V_{\text{bus}} \ge 0.95\,V_{\text{pack}}$ before Main+ closes. |
| **TC-HIL-02** | `{"cmd": "inject_fault", "pack": 2, "type": "OVERVOLTAGE", "cell_v": 4.35}` | Single cell over-voltage | Node 2 commands contactor trip; broadcasts `FAULT_CRITICAL`. | Total trip latency $< 30\text{ ms}$. |
| **TC-HIL-03** | `{"cmd": "inject_fault", "pack": 1, "type": "OVERTEMP", "temp_c": 68.0}` | Module thermal runaway | Node 2 ramps CCL/DCL to $0\text{ A}$, then drops contactors. | Contactors open; fault bit set. |
| **TC-HIL-04** | `{"cmd": "drop_can", "pack": 3, "duration_ms": 500}` | Loss of module heartbeat | Node 2 detects watchdog expiration ($> 100\text{ ms}$). | Contactor trip executed within $120\text{ ms}$. |
| **TC-HIL-05** | `{"cmd": "override_aux", "pin": "MAIN_POS", "stuck": true}` | Contactor weld simulation | Node 2 detects aux feedback mismatch when commanded OPEN. | Weld alarm asserted; system lock. |

---

### Section C: Final Project Verification and Portfolio Sign-Off

* [  ] Full test suite executed with all test cases passing:
  ```bash
  pytest -v test_hil_bess_rack.py
  ```
* [  ] Oscilloscope or logic analyzer capture recorded showing CAN bus arbitration and physical contactor drop timing.
* [  ] Public GitHub repository organized and verified:
  * `/dbc`: CAN database file defining rack and module signals.
  * `/firmware`: Node 1 (Plant Sim) and Node 2 (Master BMS) C++ source files.
  * `/daemon`: Linux C++ telemetry daemon and SunSpec Modbus TCP server.
  * `/tests`: Python `pytest` regression suite with automated latency assertions.
  * `README.md`: Architecture diagrams, hardware wiring schematics, and test logs.

* **Lead Technical Reviewer Signature:** __________________________________________________
* **Date:** ______________________________
* **Final Project Status:** Accepted [  ] / Needs Revision [  ]
