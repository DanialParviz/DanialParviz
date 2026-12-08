<h1 align="center">Danial Parviz</h1>

<p align="center">
  <b>Computer Engineering, UT Dallas</b> · Expected May 2027 · NASA L'SPACE alumnus<br>
  Embedded systems · FPGA acceleration · Avionics · Edge AI
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/danial-parviz-5075a2212/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:dxp210034@utdallas.edu"><img src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Seeking-Internships%20%26%20Full--Time-2ea44f?style=flat-square" alt="Seeking internships and full-time roles">
</p>

---

## About

Computer engineering student who works where hardware meets software: FPGA accelerator runtimes, flight avionics,
rover electronics, and AI that runs on the device. Based in Plano, TX, U.S. citizen. I'm looking for internships and
full-time roles in embedded systems, FPGA and digital design, avionics, and aerospace and defense.

## Featured repositories

| Repository | What it is |
|---|---|
| [seeking-epsilon](https://github.com/DanialParviz/seeking-epsilon) | Offline research assistant: a small local model picks the tool, Python computes every number, and a verifier audits event studies and backtests for look-ahead bias, split overlap, and missing costs. Prototype; model and real-data results pending. |
| [iot-edge-ai-capstone](https://github.com/DanialParviz/iot-edge-ai-capstone) | Raspberry Pi 5 edge AI and IoT system: sensors, TinyML, face recognition, a local Qwen2.5-3B agent, and AWS IoT Core. |
| [aquarius-cdh-design](https://github.com/DanialParviz/aquarius-cdh-design) | Command and data handling design for a lunar south pole rover (NASA L'SPACE). A concept study, not endorsed by NASA. |
| [rocket-flight-sim](https://github.com/DanialParviz/rocket-flight-sim) | 6-DOF rocket flight simulation with Monte Carlo dispersion analysis. |
| [l1-avionics-reference](https://github.com/DanialParviz/l1-avionics-reference) | Clean, CI-tested reimplementation of the L1 avionics firmware architecture on synthetic data. Not flight data. |
| [48-bit-harvard-risc-processor](https://github.com/DanialParviz/48-bit-harvard-risc-processor) | Multi-cycle Harvard processor in SystemVerilog: custom 30-bit ISA, 48-bit datapath, self-checking testbench (6 of 6 checks). |

---

## Experience

### EACAS Lab, UT Dallas · Undergraduate Research Assistant · Jun 2026 – Present
*FPGA accelerators for a real-time turbulence digital twin, under Dr. Mohamed Ibrahim*

- Co-developed a float32 2D spectral accelerator on a Zynq UltraScale+ ZCU102 (AMD XFFT core plus kernel multiplication over AXI-Stream). The 256×64 path passed simulation, synthesis, implementation, and golden comparison for four operations; the 640×96 build awaits final validation.
- Built a SystemVerilog and Python verification harness (relative L2 error ≤ 2.36×10⁻⁷ across four cases). In simulation, a streaming architecture ran **6.10×** faster than burst mode and dual engines added **1.27×**, about 180 field operations per second at 100 MHz (excluding PS and DMA overhead).
- Own the ARM-side Python runtime (AXI4-Lite registers, DMA, kernel loading, typed errors) and a software mock backend with failure injection: **8 pull requests, 2,500+ lines**, tests grown from **0 to 30**, validated against DOLFIN/FEniCS and Incompact3d to **2×10⁻⁵** relative L2, with zero regressions through a mid-project data-format change.
- Co-authoring **RAPHAT**, a DAC-targeted manuscript on reconfigurable FPGA architectures for digital twins. Wrote the literature review of FPGA-accelerated PDE solvers (spectral/FFT, lattice Boltzmann, algebraic multigrid, dynamic partial reconfiguration).

*Code lives in a private lab repository.*

### NASA L'SPACE Mission Concept Academy · CDH Systems Engineer · May – Aug 2026
*Aquarius lunar south pole rover, one of two CDH engineers*

- Co-designed the command and data handling subsystem through four gate reviews (MCR, SRR, MDR, PDR): a primary and cold standby **RAD750** flight computer pair, 64 GB redundant NAND flash, X-band telecom (256 kbps), and a **MIL-STD-1553** bus.
- Ran the RAD750 vs. LEON4FT vs. SpaceCube Mini trade study. Co-wrote requirements CDH-1 to CDH-5 and a Phase C/D verification plan (radiation test, 64 GB write/read, 1553 compatibility, failover).
- Contributed to the procurement and integration plan (component lead times of 3 to 18 months against a $250M mission cap and a Dec 1, 2028 integration date).
- *Figures such as 7.2 kg, 35 W, and TRL 7 are design targets; this was a design study and nothing was built or tested.*

### AIAA Comet Rocketry, UT Dallas · Sep 2024 – Present
**Flight Computer & GPS Systems Engineer**
- Designed L1 avionics from schematic to flight validation: ESP32 flight computer, multi-rail power, SMT assembly, and bring-up with oscilloscope and logic analyzer. Bare-metal C++ firmware achieved **50 Hz** sensor acquisition with **<2 ms jitter**, logging 20+ flight parameters over SPI to microSD.
- Developing the L3 flight computer for IREC 2026: **STM32H743** (hardware FPU for Kalman filtering, dual FDCAN) replacing the ESP32-S3, with GPS/LoRa telemetry and FreeRTOS scheduling in planning.

**Flight Simulation Engineer** · Mar – Sep 2026
- 6-DOF trajectory simulation (RocketPy) predicting apogee within **2%** of a 10,000 ft target, with a 1,000+ iteration Monte Carlo and ANSYS Fluent drag tables. A Python multiprocessing framework cut design iteration time by **75%**.

### UTD IoT Laboratory · IoT & Edge AI Systems Engineer · Sep – Nov 2026
*3-person team*
- Built a Raspberry Pi 5 smart room (VL53L0X, BME680, IMX708) over a local Mosquitto MQTT broker (6 topics) with TinyDB, AWS IoT Core to DynamoDB, a CloudWatch dashboard, and Discord alerts. Local sensing and actuator control keep working without internet.
- Ran face recognition (YuNet, EdgeFace XS) and a local Qwen2.5-3B agent (llama.cpp) behind a deterministic safety layer: **5 of 6** AI decisions matched the rules, and face match scores were 0.81 to 0.94 for known faces vs. 0.20 to 0.45 for unknown (small test set, not a benchmark).

### NASA Lunabotics, UT Dallas · Electrical Systems Engineer · Spring 2026 – Present
- Architected rover power (triple 3S 10Ah LiPo bank, distribution panel, regulation) and a CAN bus from the ESP32 to dual SPARK MAX motor controllers, using a manufactured transceiver chip over a custom PCB under tariff constraints.
- Corrected a reversed-polarity wiring fault; co-authored the NASA Systems Engineering Paper and Robot Data Report ahead of a live demonstration at Kennedy Space Center.

---

## Projects

**Blind Assistance Navigator** · Senior Design, 6-person team (2 CE, 4 EE) · Oct 2026 – May 2027
AI smart glasses for blind and low vision users: Jetson Orin Nano Super with OAK-D Lite stereo depth and ROS 2, plus an independent STM32F411 and VL53L5CX time-of-flight safety path that keeps warning if the Jetson fails. I co-authored the verification plan (a 14-row matrix, 7 baseline-vs-enhanced experiments, hardware-in-the-loop and fault-injection tests). *Current figures are design targets; nothing has been measured yet.*

**MCP Security Scanner** · Google Developer Student Groups, Team ML-1 · Sep – Nov 2026
Open-source security scanner for Model Context Protocol servers. I built the connector, manifest layer, and CLI (console, JSON, and SARIF 2.1.0 output for GitHub Code Scanning). On the team's own benchmark of 9 vulnerable servers: recall 1.00, precision 0.82, with zero findings on 36 tools from 3 public servers. *The corpus is the team's own, so this is not an independent evaluation.*

**Offline Document Q&A Assistant (RAG)** · UT Dallas CE 4201
Fully local retrieval-augmented generation (Llama 3.2 3B, ChromaDB, LangGraph) over a 53-page sensor datasheet with page citations. A persistent vector store cut load time from 3.34 s to 0.05 s, and table-aware parsing raised correctness from 85% to 100% on a 13-question test set (precision moved from 52% to 56%, and the citation rate fell from 92% to 75%).

**Critique AI** · Google Developer Student Groups · Feb – May 2026
AI assignment-feedback tool (team project). I built the Gemini-backed `/api/analyze` endpoint (up to 3 attempts with backoff, 400/429/500 handling) and the `/api/extract` PDF and Word extraction endpoint (10 MB cap, 415 on unsupported types).

**Wind Energy Power Conversion** · UTD Wind Energy Club · Sep – Dec 2024
Load-side three-phase AC-to-DC rectification: LC filter modeled in LTSpice, MOSFET high-current switching, Altium layout, and oscilloscope validation.

---

## Skills

| | |
|---|---|
| **Languages** | Python, C/C++, Java, SQL, MATLAB, Bash, Verilog, SystemVerilog, VHDL |
| **FPGA & digital design** | Vivado, Vitis HLS, ModelSim, Icarus Verilog, AXI4-Lite, AXI-Stream, DMA, Zynq UltraScale+, PYNQ |
| **Embedded & hardware** | ESP32, STM32, NVIDIA Jetson, Raspberry Pi, Embedded Linux, SPI, I2C, UART, CAN/FDCAN, LoRa, MIL-STD-1553, Altium Designer, KiCad, LTSpice |
| **AI & edge inference** | PyTorch, llama.cpp, TinyML, RAG, LangGraph, computer vision, Kalman filtering |
| **Software & cloud** | Git, GitHub Actions, Docker, pytest, AWS IoT Core, DynamoDB, MQTT, Firebase |
| **Systems engineering** | Requirements, trade studies, verification and validation, mission lifecycle reviews |

## More

- President's Education Award · Certificate of Congressional Recognition
- Languages: English, Persian (native/bilingual)
- Member, IEEE · Collegiate rugby athlete

---

<p align="center">
  <i>Open to opportunities in embedded systems, FPGA engineering, avionics, and aerospace and defense.</i><br>
  <a href="https://www.linkedin.com/in/danial-parviz-5075a2212/">LinkedIn</a> ·
  <a href="mailto:dxp210034@utdallas.edu">dxp210034@utdallas.edu</a>
</p>
