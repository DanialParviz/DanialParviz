<p align="center">
  <img src="assets/banner.svg" alt="Danial Parviz: Computer Engineer. Embedded systems, FPGA acceleration, avionics, edge AI" width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/danial-parviz-5075a2212/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:dxp210034@utdallas.edu"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Open%20to-Internships%20%26%20Full--Time-2ea44f?style=for-the-badge" alt="Open to internships and full-time roles">
</p>

<p align="center">
  <a href="#by-the-numbers">Numbers</a> ·
  <a href="#featured-work">Featured work</a> ·
  <a href="#systems-i-have-designed">Systems</a> ·
  <a href="#experience">Experience</a> ·
  <a href="#projects">Projects</a> ·
  <a href="#skills">Skills</a>
</p>

## About

I'm a computer engineering student who works where hardware meets software: **FPGA accelerator runtimes, flight avionics,
rover electronics, and AI that runs on the device.** Based in Plano, TX. U.S. citizen. I'm looking for internships and
full-time roles in embedded systems, FPGA and digital design, avionics, and aerospace and defense.

## By the numbers

<p align="center">
  <img src="assets/metrics.svg" alt="Key metrics: 6.10x streaming speedup, 2.36e-7 L2 error, 0 to 30 tests, 50 Hz avionics loop, 75 percent faster design iteration, 85 to 100 percent RAG correctness" width="100%">
</p>

<sub>Every figure comes from my own work and is described in context below. Design-study figures are labeled as targets, and small test sets are labeled as such.</sub>

## Featured work

| | Project | Why it matters |
|---|---|---|
| **FPGA** | **Turbulence digital twin accelerator** · EACAS Lab *(private lab repo)* | Float32 2D spectral accelerator on a Zynq UltraScale+ ZCU102 with a Python runtime, mock backend, and RTL-vs-golden verification. Co-authoring a DAC-targeted paper. |
| **Space** | [**Aquarius CDH design**](https://github.com/DanialParviz/aquarius-cdh-design) · NASA L'SPACE | Command and data handling for a lunar south pole rover, from a RAD750 trade study through four gate reviews. Concept study, not NASA endorsed. |
| **Edge AI** | [**Seeking Epsilon**](https://github.com/DanialParviz/seeking-epsilon) | Offline research assistant: a small local model picks the tool, Python does the math, and a verifier audits results for look-ahead bias. Prototype; model and real-data results pending. |
| **Edge AI** | [**IoT edge AI capstone**](https://github.com/DanialParviz/iot-edge-ai-capstone) | Raspberry Pi 5 smart room with TinyML, face recognition, a local Qwen2.5-3B agent, and AWS IoT Core. |
| **Avionics** | [**Rocket flight simulator**](https://github.com/DanialParviz/rocket-flight-sim) · [**L1 avionics reference**](https://github.com/DanialParviz/l1-avionics-reference) | 6-DOF simulation with Monte Carlo analysis, plus a CI-tested reimplementation of the flight firmware architecture (synthetic data, not flight data). |
| **RTL** | [**48-bit Harvard RISC processor**](https://github.com/DanialParviz/48-bit-harvard-risc-processor) | Custom 30-bit ISA, 48-bit datapath, multi-cycle FSM, self-checking testbench (6 of 6 checks). |

## Systems I have designed

### FPGA accelerator: ARM runtime and fabric dataflow
```mermaid
flowchart LR
  subgraph PS["ARM (Zynq PS): Python runtime"]
    R["Register access<br/>AXI4-Lite"]
    K["Kernel table loader"]
    D["DMA driver<br/>typed errors"]
  end
  subgraph PL["FPGA fabric (PL): ZCU102"]
    MM["MM2S DMA"] --> F1["XFFT"] --> KM["Kernel multiply"] --> F2["Inverse FFT"] --> S2["S2MM DMA"]
  end
  R -. control .-> MM
  K -. kernels .-> KM
  D --> MM
  S2 --> M[("Output field<br/>checked vs. golden model")]
```

<sub>EACAS Lab · measured in simulation and golden-model comparison on the 256×64 path; the 640×96 build awaits final validation.</sub>

### Seeking Epsilon: tool-grounded, verified research assistant
```mermaid
flowchart LR
  Q([Question]) --> P["Local small model<br/>llama.cpp, loopback only"]
  P -->|"validated tool call"| T{{"Tool registry<br/>schema-checked arguments"}}
  T --> E["Event study<br/>market model, CAR"]
  T --> B["Backtest and risk<br/>costs, VaR, ES"]
  E --> V["Verify engine"]
  B --> V
  V -->|"flaws found"| C["Correct and rerun"]
  V --> A(["Grounded answer<br/>plus audit trail"])
  C --> A
```

<sub>The language model never computes a number. It only chooses a tool, and every result is audited before it is shown.</sub>

<details>
<summary><b>More system diagrams</b> (Aquarius CDH, smart glasses safety path, rocket avionics)</summary>

### Aquarius CDH architecture (NASA L'SPACE design study)
```mermaid
flowchart TB
  subgraph FC["Flight computers (design)"]
    P["RAD750 primary"]
    S["RAD750 cold standby"]
  end
  BUS{{"MIL-STD-1553 bus<br/>flight computer is bus controller"}}
  P --- BUS
  S -. failover .- BUS
  BUS --- N[("64 GB redundant NAND")]
  BUS --- T["X-band telecom<br/>256 kbps"]
  T --- HGA["HGA"]
  T -. fallback .- LGA["LGA"]
```

<sub>Design targets from the concept study (7.2 kg, 35 W, TRL 7). Nothing was built or tested.</sub>

### Blind Assistance Navigator: independent safety path (Senior Design)
```mermaid
flowchart LR
  subgraph J["Jetson Orin Nano Super: perception"]
    CAM["OAK-D Lite<br/>stereo depth"] --> DET["Detection and tracking"] --> G["Risk-aware guidance"]
  end
  subgraph M["STM32F411: independent safety path"]
    TOF["VL53L5CX ToF<br/>8x8 zones"] --> SG["Safety gate"] --> AL["Buzzer and haptics"]
  end
  J -- heartbeat --> M
  G --> AUD["Audio guidance"]
  SG -. "Jetson silent: warn anyway" .-> AL
```

<sub>Senior Design at the critical design review stage. Figures are design targets; nothing has been measured yet.</sub>

### Rocket avionics: L1 to L3
```mermaid
flowchart LR
  subgraph L1["L1 avionics"]
    A1["ESP32<br/>50 Hz loop"] --- B1["BMP280 on I2C"]
    A1 --- C1["microSD on SPI"]
  end
  subgraph L3["L3 flight computer (in development)"]
    A3["STM32H743<br/>Cortex-M7 with FPU"] --- B3["Sensors on dedicated SPI"]
    A3 --- C3["Dual FDCAN"]
    A3 --- D3["Kalman filter fusion"]
  end
  L1 ==> L3
```

</details>

## Experience

<details open>
<summary><b>EACAS Lab, UT Dallas</b> · Undergraduate Research Assistant · Jun 2026 – Present</summary>

*FPGA accelerators for a real-time turbulence digital twin, under Dr. Mohamed Ibrahim*

- Co-developed a float32 2D spectral accelerator on a Zynq UltraScale+ ZCU102 (AMD XFFT core plus kernel multiplication over AXI-Stream). The 256×64 path passed simulation, synthesis, implementation, and golden comparison for four operations; the 640×96 build awaits final validation.
- Built a SystemVerilog and Python verification harness (relative L2 error ≤ 2.36×10⁻⁷ across four cases). In simulation, a streaming architecture ran **6.10×** faster than burst mode and dual engines added **1.27×**, about 180 field operations per second at 100 MHz (excluding PS and DMA overhead).
- Own the ARM-side Python runtime (AXI4-Lite registers, DMA, kernel loading, typed errors) and a software mock backend with failure injection: **8 pull requests, 2,500+ lines**, tests grown from **0 to 30**, validated against DOLFIN/FEniCS and Incompact3d to **2×10⁻⁵** relative L2, with zero regressions through a mid-project data-format change.
- Co-authoring **RAPHAT**, a DAC-targeted manuscript on reconfigurable FPGA architectures for digital twins. Wrote the literature review of FPGA-accelerated PDE solvers.

</details>

<details open>
<summary><b>NASA L'SPACE Mission Concept Academy</b> · CDH Systems Engineer · May – Aug 2026</summary>

*Aquarius lunar south pole rover, one of two CDH engineers*

- Co-designed the command and data handling subsystem through four gate reviews (MCR, SRR, MDR, PDR): a primary and cold standby **RAD750** flight computer pair, 64 GB redundant NAND flash, X-band telecom (256 kbps), and a **MIL-STD-1553** bus.
- Ran the RAD750 vs. LEON4FT vs. SpaceCube Mini trade study. Co-wrote requirements CDH-1 to CDH-5 and a Phase C/D verification plan (radiation test, 64 GB write/read, 1553 compatibility, failover).
- Contributed to the procurement and integration plan (component lead times of 3 to 18 months against a $250M mission cap and a Dec 1, 2028 integration date).
- *Figures such as 7.2 kg, 35 W, and TRL 7 are design targets; this was a design study and nothing was built or tested.*

</details>

<details>
<summary><b>AIAA Comet Rocketry, UT Dallas</b> · Flight Computer & GPS Systems Engineer · Sep 2024 – Present</summary>

- Designed L1 avionics from schematic to flight validation: ESP32 flight computer, multi-rail power, SMT assembly, and bring-up with oscilloscope and logic analyzer. Bare-metal C++ firmware achieved **50 Hz** sensor acquisition with **<2 ms jitter**, logging 20+ flight parameters over SPI to microSD.
- Developing the L3 flight computer for IREC 2026: **STM32H743** (hardware FPU for Kalman filtering, dual FDCAN) replacing the ESP32-S3, with GPS/LoRa telemetry and FreeRTOS scheduling in planning.
- **Flight Simulation Engineer (Mar – Sep 2026):** 6-DOF trajectory simulation (RocketPy) predicting apogee within **2%** of a 10,000 ft target, with a 1,000+ iteration Monte Carlo and ANSYS Fluent drag tables. A Python multiprocessing framework cut design iteration time by **75%**.

</details>

<details>
<summary><b>UTD IoT Laboratory</b> · IoT & Edge AI Systems Engineer · Sep – Nov 2026 · 3-person team</summary>

- Built a Raspberry Pi 5 smart room (VL53L0X, BME680, IMX708) over a local Mosquitto MQTT broker (6 topics) with TinyDB, AWS IoT Core to DynamoDB, a CloudWatch dashboard, and Discord alerts. Local sensing and actuator control keep working without internet.
- Ran face recognition (YuNet, EdgeFace XS) and a local Qwen2.5-3B agent (llama.cpp) behind a deterministic safety layer: **5 of 6** AI decisions matched the rules, and face match scores were 0.81 to 0.94 for known faces vs. 0.20 to 0.45 for unknown (small test set, not a benchmark).

</details>

<details>
<summary><b>NASA Lunabotics, UT Dallas</b> · Electrical Systems Engineer · Spring 2026 – Present</summary>

- Architected rover power (triple 3S 10Ah LiPo bank, distribution panel, regulation) and a CAN bus from the ESP32 to dual SPARK MAX motor controllers, using a manufactured transceiver chip over a custom PCB under tariff constraints.
- Corrected a reversed-polarity wiring fault; co-authored the NASA Systems Engineering Paper and Robot Data Report ahead of a live demonstration at Kennedy Space Center.

</details>

### Timeline
```mermaid
gantt
  title Engineering timeline, Sep 2024 to May 2027
  dateFormat YYYY-MM
  axisFormat %b %Y
  section Aerospace
  L1 rocket avionics            :2024-09, 2024-12
  Flight simulation             :2026-03, 2026-09
  L3 flight computer            :2026-09, 2026-12
  NASA L'SPACE CDH design       :2026-05, 2026-08
  Lunabotics rover electronics  :2026-02, 2026-12
  section FPGA and hardware
  Wind energy power electronics :2024-09, 2024-12
  48-bit RISC processor         :2025-08, 2025-12
  EACAS FPGA research           :2026-06, 2026-12
  section Software and edge AI
  Critique AI backend           :2026-02, 2026-05
  IoT edge AI system            :2026-09, 2026-11
  MCP security scanner          :2026-09, 2026-11
  section Capstone
  Senior Design                 :2026-10, 2027-05
```

## Projects

<details>
<summary><b>Blind Assistance Navigator</b> · Senior Design, 6-person team (2 CE, 4 EE) · Oct 2026 – May 2027</summary>

AI smart glasses for blind and low vision users: Jetson Orin Nano Super with OAK-D Lite stereo depth and ROS 2, plus an independent STM32F411 and VL53L5CX time-of-flight safety path that keeps warning if the Jetson fails. I co-authored the verification plan (a 14-row matrix, 7 baseline-vs-enhanced experiments, hardware-in-the-loop and fault-injection tests). *Current figures are design targets; nothing has been measured yet.*

</details>

<details>
<summary><b>MCP Security Scanner</b> · Google Developer Student Groups, Team ML-1 · Sep – Nov 2026</summary>

Open-source security scanner for Model Context Protocol servers. I built the connector, manifest layer, and CLI (console, JSON, and SARIF 2.1.0 output for GitHub Code Scanning). On the team's own benchmark of 9 vulnerable servers: recall 1.00, precision 0.82, with zero findings on 36 tools from 3 public servers. *The corpus is the team's own, so this is not an independent evaluation.*

</details>

<details>
<summary><b>Offline Document Q&A Assistant (RAG)</b> · UT Dallas CE 4201</summary>

Fully local retrieval-augmented generation (Llama 3.2 3B, ChromaDB, LangGraph) over a 53-page sensor datasheet with page citations. A persistent vector store cut load time from 3.34 s to 0.05 s, and table-aware parsing raised correctness from 85% to 100% on a 13-question test set (precision moved from 52% to 56%, and the citation rate fell from 92% to 75%).

</details>

<details>
<summary><b>Critique AI</b> · Google Developer Student Groups · Feb – May 2026</summary>

AI assignment-feedback tool (team project). I built the Gemini-backed `/api/analyze` endpoint (up to 3 attempts with backoff, 400/429/500 handling) and the `/api/extract` PDF and Word extraction endpoint (10 MB cap, 415 on unsupported types).

</details>

<details>
<summary><b>Wind Energy Power Conversion</b> · UTD Wind Energy Club · Sep – Dec 2024</summary>

Load-side three-phase AC-to-DC rectification: LC filter modeled in LTSpice, MOSFET high-current switching, Altium layout, and oscilloscope validation.

</details>

## Skills

<table>
  <tr><td><b>Languages</b></td><td>
    <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
    <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
    <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black" alt="C">
    <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java">
    <img src="https://img.shields.io/badge/SystemVerilog-8A2BE2?style=flat-square" alt="SystemVerilog">
    <img src="https://img.shields.io/badge/VHDL-5C6BC0?style=flat-square" alt="VHDL">
    <img src="https://img.shields.io/badge/MATLAB-0076A8?style=flat-square" alt="MATLAB">
    <img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" alt="Bash">
    <img src="https://img.shields.io/badge/SQL-336791?style=flat-square" alt="SQL">
  </td></tr>
  <tr><td><b>FPGA and digital design</b></td><td>
    <img src="https://img.shields.io/badge/Vivado-E4002B?style=flat-square" alt="Vivado">
    <img src="https://img.shields.io/badge/Vitis%20HLS-E4002B?style=flat-square" alt="Vitis HLS">
    <img src="https://img.shields.io/badge/ModelSim-1F6FEB?style=flat-square" alt="ModelSim">
    <img src="https://img.shields.io/badge/Zynq%20UltraScale%2B-ED1C24?style=flat-square" alt="Zynq UltraScale+">
    <img src="https://img.shields.io/badge/AXI4--Lite%20%2F%20AXI--Stream%20%2F%20DMA-555?style=flat-square" alt="AXI4-Lite, AXI-Stream, DMA">
    <img src="https://img.shields.io/badge/PYNQ-F7931E?style=flat-square" alt="PYNQ">
  </td></tr>
  <tr><td><b>Embedded and hardware</b></td><td>
    <img src="https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white" alt="ESP32">
    <img src="https://img.shields.io/badge/STM32-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white" alt="STM32">
    <img src="https://img.shields.io/badge/NVIDIA%20Jetson-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="NVIDIA Jetson">
    <img src="https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white" alt="Raspberry Pi">
    <img src="https://img.shields.io/badge/Embedded%20Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Embedded Linux">
    <img src="https://img.shields.io/badge/SPI%20%C2%B7%20I2C%20%C2%B7%20UART%20%C2%B7%20CAN%20%C2%B7%20LoRa-555?style=flat-square" alt="SPI, I2C, UART, CAN, LoRa">
    <img src="https://img.shields.io/badge/MIL--STD--1553-555?style=flat-square" alt="MIL-STD-1553">
  </td></tr>
  <tr><td><b>PCB and analysis</b></td><td>
    <img src="https://img.shields.io/badge/Altium-F5A800?style=flat-square" alt="Altium Designer">
    <img src="https://img.shields.io/badge/KiCad-314CB0?style=flat-square&logo=kicad&logoColor=white" alt="KiCad">
    <img src="https://img.shields.io/badge/LTSpice-444?style=flat-square" alt="LTSpice">
    <img src="https://img.shields.io/badge/ANSYS%20Fluent-FFB71B?style=flat-square" alt="ANSYS Fluent">
    <img src="https://img.shields.io/badge/RocketPy-D33?style=flat-square" alt="RocketPy">
  </td></tr>
  <tr><td><b>AI and edge inference</b></td><td>
    <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
    <img src="https://img.shields.io/badge/llama.cpp-000000?style=flat-square" alt="llama.cpp">
    <img src="https://img.shields.io/badge/TinyML-00ADD8?style=flat-square" alt="TinyML">
    <img src="https://img.shields.io/badge/RAG%20%2F%20LangGraph-1C3C3C?style=flat-square" alt="RAG and LangGraph">
    <img src="https://img.shields.io/badge/Computer%20Vision-5C3EE8?style=flat-square" alt="Computer vision">
  </td></tr>
  <tr><td><b>Software and cloud</b></td><td>
    <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">
    <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
    <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
    <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest">
    <img src="https://img.shields.io/badge/AWS%20IoT%20Core%20%2F%20DynamoDB-FF9900?style=flat-square&logo=amazonaws&logoColor=white" alt="AWS IoT Core and DynamoDB">
    <img src="https://img.shields.io/badge/MQTT-3C5280?style=flat-square&logo=eclipsemosquitto&logoColor=white" alt="MQTT">
  </td></tr>
</table>

## More

- President's Education Award · Certificate of Congressional Recognition
- Languages: English, Persian (native/bilingual)
- Member, IEEE · Collegiate rugby athlete

---

<p align="center">
  <b>Let's build something.</b><br>
  <a href="https://www.linkedin.com/in/danial-parviz-5075a2212/">LinkedIn</a> ·
  <a href="mailto:dxp210034@utdallas.edu">dxp210034@utdallas.edu</a>
</p>
