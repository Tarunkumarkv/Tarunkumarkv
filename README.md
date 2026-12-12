# Tarun Kumar K.V

**Digital VLSI, RTL Design & Physical Implementation** · B.Tech ECE @ Manipal Institute of Technology (MAHE, '27)

[**Portfolio — tarunkumarkv.github.io ↗**](https://tarunkumarkv.github.io) &nbsp;·&nbsp; [**LinkedIn — tarun-kumar ↗**](https://www.linkedin.com/in/tarun-kumar-133b012b8) &nbsp;·&nbsp; [**kvtarun2005@gmail.com**](mailto:kvtarun2005@gmail.com)

---

### Engineering Focus

Undergraduate in **Electronics & Communication Engineering** focused on **synthesizable Verilog RTL**, **finite-state control datapaths**, and **open-source RTL-to-GDSII physical implementation** targeting the **SkyWater 130nm (`sky130_fd_sc_hd`)** technology node, alongside **STM32 embedded instrumentation** and **production hardware validation**.

```text
+-------------------+     +-------------------+     +-----------------------+     +----------------------+
|   RTL & Datapath  | --> |  Logic Synthesis  | --> |  Place, CTS & Route   | --> |   Physical Signoff   |
|  Verilog-2001 HDL |     |  Yosys / Gate NL  |     |  OpenLane 2 / OpenROAD|     |  OpenSTA / Magic DRC |
|  iverilog + VCD   |     |  sky130_fd_sc_hd  |     |  TritonRoute / PDN    |     |  Netgen LVS / KLayout|
+-------------------+     +-------------------+     +-----------------------+     +----------------------+
```

---

### Flagship Silicon Implementation — [`Ultrasonic-Parking-Sensor-ASIC`](https://github.com/Tarunkumarkv/Ultrasonic-Parking-Sensor-ASIC)

Deterministic 20 MHz digital controller for HC-SR04 time-of-flight distance measurement, taken from behavioral Verilog RTL to DRC/LVS-clean GDSII in **OpenLane 2** (`sky130_fd_sc_hd`). **Presented as a first-author IEEE conference paper at ISENSE 2026 (IIIT Kottayam · IEEE Kerala Section, Dec 11–12, 2026; IEEE PDF eXpress Approved for IEEE Xplore, Paper ID `2026349749`).**

> [**Explore Interactive Die Floorplan & 20 MHz FSM Waveform Analyzer →**](https://tarunkumarkv.github.io/#floorplan)

| Parameter | Post-Layout Value | Signoff Metric | Post-Layout Value |
| :--- | :--- | :--- | :--- |
| **Technology / Library** | SkyWater 130nm (`sky130_fd_sc_hd`) | **Setup Slack (`nom_tt_025C_1v80`)** | `+37.68 ns` (`r2r: +47.31 ns`, `0` vio) |
| **Clock Target** | `20 MHz` (`50.0 ns` period) | **Setup Slack (`nom_ss_100C_1v60`)** | `+35.40 ns` (`r2r: +44.66 ns`, `0` vio) |
| **Die / Core Area** | `6,591.53 µm²` / `4,057.64 µm²` | **Hold Slack (`min_ff_n40C_1v95`)** | `+0.114 ns` (`0` hold violations) |
| **StdCell Area / Util.** | `2,209.62 µm²` (`54.46%` core util.) | **Total Power (`tt_025C_1v80`)** | `66.77 µW` (`53.4 µW` int · `13.4 µW` sw) |
| **Standard Cells** | `246` (`31` DFFs · `108` comb · `8` CTS) | **Physical Verification** | `0` Magic DRC · `0` KLayout DRC · `0` LVS |

---

### Hardware & Engineering Dossier

| Project | Domain | Architecture & Key Results |
| :--- | :--- | :--- |
| **[Ultrasonic Parking Sensor ASIC](https://github.com/Tarunkumarkv/Ultrasonic-Parking-Sensor-ASIC)** | `RTL-to-GDSII` `Sky130` | 5-state FSM controller, 10-bit `10 µs` trigger counter (`200` cycles @ `20 MHz`), 16-bit echo width counter, combinational threshold comparator; full GDSII signoff in OpenLane 2. |
| **[Parameterized N-Bit Booth Multiplier](https://github.com/Tarunkumarkv/N-bit-Booth-s-Algorithm)** | `Verilog HDL` `Arithmetic` | Scalable Radix-2 signed two's complement multiplier (`#(.n())`) using `{Q[0], Q_-1}` bit-pair encoding and arithmetic right-shift accumulator datapath. |
| **[4-Bit Synchronous Up-Counter](https://github.com/Tarunkumarkv/4-bit-synchronous-up-counter)** | `Verilog HDL` `Sequential` | 4-bit synchronous binary up-counter with asynchronous active-high reset and self-checking VCD waveform verification in Icarus Verilog & GTKWave. |
| **STM32 Real-Time Air Quality Monitor** | `STM32F103` `Embedded C` | Multi-sensor domestic environmental telemetry node interfacing `STM32F103C8T6` (Blue Pill) with `MQ-135` gas, `PM2.5` optical dust, and `DS18B20` 1-Wire temperature sensors via `ST-Link V2`. |
| **50-Node MANET AODV Black Hole Analysis** | `Network Sim` `AODV` | Simulated sequence-number spoofing and packet-drop injection in a 50-node Mobile Ad-hoc Network, quantifying Packet Delivery Ratio (PDR) collapse from `98%` baseline to `<20%`. |
| **74-Series 4-Bit Binary ALU Calculator** | `Discrete TTL` `Proteus` | Board-level 4-bit adder, subtractor, and multiplier built entirely from 74-series TTL ICs (`7483`, `7404`, `7408`, `74153`) with 2-bit operation select and LED readout. |

---

### Publication

* **Design and Implementation of an Ultrasonic Parking Sensor ASIC** — **Tarun Kumar KV** (First Author & Presenter), Shounak De
  * Presented at the **2nd International Conference on Smart Electronics and Communication Systems (ISENSE 2026)**, IEEE Kerala Section · Dept. of ECE, **Indian Institute of Information Technology (IIIT) Kottayam** *(Dec 11–12, 2026)*.
  * Camera-ready manuscript verified and **Approved via IEEE PDF eXpress** for **IEEE Xplore** proceedings (`Conference ID: 70654X` · `Paper ID: 2026349749` · `Certificate No.: IIITK/ISENSE/2026/PAPER/031`).

---

### Industry Experience

* **Production Line Technician Intern — Accessteq Systems Pvt Ltd** *(Chennai, India · Jun 2026 – Jul 2026)*
  * Executed hardware assembly and circuit validation applying through-hole and SMD soldering techniques utilizing solder paste, stencils, and hot-air rework stations.
  * Interfaced Grove NFC V1.1 embedded modules with mainboards, configuring `UART`, `SPI`, and `I2C` communication protocols and performing precision wire splicing for secure hardware integration.

---

### Technical Stack & Certifications

* **Digital VLSI & Physical Design:** Verilog HDL, RTL Synthesis, FSM Datapaths, Static Timing Analysis (STA), OpenLane 2, OpenROAD, Yosys, KLayout, Magic, Netgen, Icarus Verilog (`iverilog`), GTKWave, Xilinx Vivado
* **Circuit Simulation & Embedded Systems:** LTspice, NI Multisim, Proteus, STM32 (`STM32F103C8T6`), Keil µVision 4, Arduino, UART / SPI / I2C, Grove NFC V1.1, SMD & Through-Hole Soldering, Hot-Air Rework
* **Programming & Computing:** Verilog, C, Basic Python, Assembly Language, MATLAB
* **Certifications:**
  * *VLSI Physical Design with Timing Analysis* — **NPTEL**
  * *VLSI Design Flow: RTL to GDS* — **NPTEL**
  * *C-Based VLSI Design* — **NPTEL**
  * *Algorithmic Thinking* · *Principles of Computing (Parts 1 & 2)* · *An Introduction to Interactive Programming in Python* — **Coursera**
