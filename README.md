![Guhan K — Embedded Systems and IoT Engineering Workstation Header](./assets/workstation-header.svg)

**Embedded Systems × Connected Intelligence × Practical Engineering**  
Third-year Electronics & Communication Engineering student building connected hardware, microcontroller firmware, and supporting software systems.

[Portfolio](https://guhan-portfolio-amber.vercel.app) · [LinkedIn](https://www.linkedin.com/in/guhan-k-628aa8331/) · [Email](mailto:guhank14@gmail.com) · [GitHub](https://github.com/guhan-star)

---

## Engineering Overview

I am a third-year **B.E. Electronics and Communication Engineering** student at **Velalar College of Engineering and Technology** (Tiruchengode, Tamil Nadu, India), working toward a career in **Embedded Systems and IoT Engineering**.

My work focuses on connecting physical hardware with reliable software—interfacing microcontrollers and sensors, establishing wireless communication links, and building the desktop, web, or analytics tools that make device data useful. I learn by building end-to-end prototypes and documenting both what works today and what remains future work.

![Four-layer Embedded Systems Engineering Stack](./assets/lab-architecture.svg)

---

## Current Engineering Focus

- **Embedded Firmware & PCB Workflows:** Practicing microcontroller interfacing, sensor calibration, and schematic/PCB design in KiCad on ESP32 and Arduino platforms.
- **Cloud-Only AI & Lightweight Desktop Client:** Advancing [J.A.R.V.I.S.](https://github.com/guhan-star/J.A.R.V.I.S) around a strict split where heavy AI reasoning and orchestration live in the cloud while the Windows client stays lightweight for local interaction and approved laptop operations.
- **Hardware Lab Tooling:** Refining [Component Logger](https://github.com/guhan-star/Component-Logger) for component inventory, lending custody tracking, and collaborative BOM management.

---

## Featured Engineering Projects

### Project E.C.H.O. — Distributed ESP32 & LoRa Monitoring Network

- **Problem Addressed:** Providing environmental and motion visibility across distributed sensor points without depending on cellular coverage or existing Wi-Fi infrastructure.
- **Engineering Approach:** Built a three-node (`Node A`, `Node B`, `Node C`) wireless sensor network using identical radio settings on 433 MHz LoRa. Each node samples local sensors, broadcasts formatted packets (`<ID>:<accel>,<tilt>,<temp>,<humidity>`), receives packets from sibling nodes, and hosts a local Wi-Fi Access Point dashboard.
- **Technologies:** ESP32, SX1278 LoRa (433 MHz), MPU6050, DHT11, C++ / Arduino, embedded Wi-Fi web server.
- **Implemented Capabilities:**
  - Local sensing of acceleration magnitude, tilt angle, temperature, and humidity.
  - Direct peer-to-peer / broadcast LoRa packet exchange between Nodes A, B, and C.
  - Heartbeat LED, danger-threshold alert LED, and auto-refreshing browser dashboard on each node.
  - *Scope boundary:* Current firmware implements direct peer/broadcast communication; multi-hop packet forwarding and dynamic mesh routing are documented as future work, not implemented features.
- **Current Status:** Prototype / Educational Project.
- **Links:** [Repository](https://github.com/guhan-star/Project-ECHO) · [Project Documentation](https://github.com/guhan-star/Project-ECHO/blob/main/Project-ECHO-README.md)

---

### J.A.R.V.I.S. Desktop — Cloud-AI Protocol & Lightweight Windows Client

- **Problem Addressed:** Building a responsive Windows desktop assistant without running heavy AI reasoning, multi-agent orchestration, or permanent memory locally on the user's laptop.
- **Engineering Approach:** Follows a **cloud-only AI architecture** where heavy AI reasoning and orchestration belong in the cloud, while the Windows client remains lightweight to handle local HUD interaction, audio/visual feedback, and approved laptop operations.
- **Technologies:** Electron, React, TypeScript, Vite, Node.js, Windows Named Pipes, DPAPI `safeStorage`, Gemini API integration.
- **Implemented Capabilities:**
  - Electron + React HUD with live OS CPU/RAM telemetry (`os` bindings) and DPAPI credential storage.
  - Unprivileged Windows background agent runtime supervised over an authenticated Windows Named Pipe.
  - Typed `CloudEnvelope` WebSocket protocol (`cloudProtocol/`) verified locally with mock transport tests.
  - *Scope boundary:* The external cloud AI backend server is not yet deployed; cloud protocol behavior is currently verified against local mock transports.
- **Current Status:** Active Development (local client and protocol verified; cloud backend pending).
- **Links:** [Repository](https://github.com/guhan-star/J.A.R.V.I.S) · [Cloud Protocol Docs](https://github.com/guhan-star/J.A.R.V.I.S/blob/main/docs/CLOUD_PROTOCOL.md) · [Windows Agent Docs](https://github.com/guhan-star/J.A.R.V.I.S/blob/main/docs/WINDOWS_AGENT.md)

---

### IoT Sentinel — Network Botnet Detection Prototype

- **Problem Addressed:** Detecting anomalous and botnet-like traffic generated by compromised IoT devices on a local network.
- **Engineering Approach:** Separated the system into a packet-capturing dashboard service (`dashboard/`) and an ML inference service (`ai_brain/`). Live packets are captured with Scapy, transformed into behavioral flow features (packet rates and byte ratios), and classified by a trained model.
- **Technologies:** Python, `XGBoost`, `scikit-learn`, `Scapy`, `Flask`, `pandas`, `matplotlib`, HTML/JavaScript.
- **Implemented Capabilities:**
  - XGBoost model training pipeline (`trainer.py`) using the IoT23 dataset.
  - Live Scapy traffic capture (`sniffer.py`), Flask prediction API, CSV logging, and web alert dashboard (`dashboard.html`).
  - Basic heuristic indicators (TTL checks and latency estimates) shown as supporting context; intended as prototype-level signals rather than production-grade security detection or forensic attribution.
- **Current Status:** Hackathon Prototype.
- **Links:** [Repository](https://github.com/guhan-star/Iot-Sentinal)

---

### DeepSea Border Security System — Maritime Monitoring Frontend

- **Problem Addressed:** Supporting coastal situational awareness and helping fishing vessels recognize proximity to maritime borders and restricted zones.
- **Engineering Approach:** Built a browser-based Coast Guard surveillance interface and companion vessel display prototype to visualize zone boundaries, simulated vessel telemetry, and power-state transitions.
- **Technologies:** HTML5, CSS3, JavaScript (interactive SVG maritime map and client-side state simulation).
- **Implemented Capabilities:**
  - Interactive SVG map displaying Safe, Border, and Restricted zones, vessel markers, and distance-to-border views.
  - Simulated vessel activity logs (`NORMAL`, `POWER_CUT`, `SOS`, `FISHING_START`), alert feed, and `MAIN` / `SECONDARY` power-source indicators.
  - *Hardware vs. simulation distinction:* The web dashboard and vessel display UI are implemented in frontend code; GPS receivers, deep-sea radio links, and internal backup battery hardware are simulated/proposed integrations rather than connected physical hardware.
- **Current Status:** Frontend Prototype.
- **Links:** [Repository](https://github.com/guhan-star/DeepSea-Border-Security-System)

---

### Component Logger — Electronics Inventory & Custody Platform

- **Problem Addressed:** Tracking electronic components, stock quantities, borrowed parts, and procurement receipts across student hardware projects and lab workbenches.
- **Engineering Approach:** Built a full-stack web application with atomic database transactions for stock/custody updates, token-hashed email verification and session revocation, Upstash Redis rate limiting, and snapshot-based Bill of Materials (BOM) sharing.
- **Technologies:** Next.js 16, React 19, TypeScript, Tailwind CSS v4, PostgreSQL (Supabase), Prisma ORM, Upstash Redis, Resend.
- **Implemented Capabilities:**
  - Component inventory management with atomic lending/return custody tracking (`/loans`).
  - Receipt review staging and batch commit workflow (`/receipt-review`) for JPEG, PNG, WebP, and PDF invoices.
  - Collaborative project BOM sharing (up to 6 members) with field-level privacy controls.
- **Current Status:** Active Web Application (deployed on Vercel).
- **Links:** [Repository](https://github.com/guhan-star/Component-Logger) · [Live Application](https://component-logger.vercel.app)

---

## Applied Software & Analytics Projects

### Smart Manufacturing Predictive Quality Analytics
- **Workflow & Dataset:** Uses the official **UCI SECOM** semiconductor manufacturing dataset across a 4-phase pipeline: SHA-256 data audit, fit/transform cleaning and BH-FDR statistical testing, chronological Train/Validation/Test modeling (`Dummy_Majority`, `LogisticRegression`, `RandomForest`, `HistGradientBoosting`), and an interactive Streamlit dashboard.
- **Technologies:** Python, `scikit-learn`, `pandas`, `Streamlit`, `pytest`, GitHub Actions CI.
- **Status:** Completed academic ML workflow (Phases 1–4) with automated tests; not deployed in an industrial manufacturing environment.
- **Link:** [guhan-star/smart-manufacturing-predictive-quality-analytics](https://github.com/guhan-star/smart-manufacturing-predictive-quality-analytics)

### Smart Energy Analytics
- **Workflow & Dataset:** Uses the **UCI Tetouan City** power consumption dataset (`52,416` 10-minute observations) for data cleaning, causal feature engineering, chronological train/validation/test demand forecasting, and an interactive Streamlit monitoring dashboard.
- **Technologies:** Python, `scikit-learn`, `pandas`, `Streamlit`, Jupyter Notebooks.
- **Status:** Completed academic Team 4 ML pipeline and local Streamlit dashboard; not a production grid deployment.
- **Link:** [guhan-star/smart-energy-analytics](https://github.com/guhan-star/smart-energy-analytics)

### PyScan Port Scanner
- **Scope & Limitations:** A minimal, multi-threaded Python TCP port scanner using only the standard library. Hardcoded to scan well-known IPv4 TCP ports **`1–1024`** on **`127.0.0.1`** with a `0.5s` socket timeout. Intended strictly for authorized local diagnostics and educational networking study.
- **Technologies:** Python 3.8+ (standard library `socket` and threading).
- **Status:** Completed CLI Utility.
- **Link:** [guhan-star/pyscan-port-scanner](https://github.com/guhan-star/pyscan-port-scanner)

---

## Technical Skills & Tools

### Demonstrated in Projects
- **Programming Languages:** `C`, `C++`, `Python`, `TypeScript`, `JavaScript`, `HTML5`, `CSS3`
- **Microcontrollers & Embedded Platforms:** `ESP32`, `ESP32-S3`, `Arduino`
- **Electronics & Sensors:** `MPU6050` (accelerometer/gyroscope), `DHT11` (temperature/humidity), `SX1278` LoRa transceiver, benchtop circuit bring-up
- **Firmware Development:** Sensor polling, threshold alerting, serial/LED diagnostics, embedded Wi-Fi Access Point web servers
- **IoT & Communication:** 433 MHz LoRa peer/broadcast telemetry, Wi-Fi AP, WebSockets, Windows Named Pipe IPC
- **Networking:** Packet capture with `Scapy`, flow-feature extraction, TCP socket scanning
- **Edge AI & Machine Learning:** `XGBoost`, `scikit-learn`, `pandas`, chronological train/val/test evaluation
- **Software Development:** `React`, `Next.js`, `Electron`, `Vite`, `Flask`, `FastAPI`, `Streamlit`, `PostgreSQL (Prisma)`, `Tailwind CSS`
- **Engineering Tools:** `Git`, `GitHub`, `VS Code`, `MATLAB`, `Vercel`, `Supabase`, `pytest`

### Currently Learning & Exploring
- **Electronics & PCB Design:** Schematic capture and multi-layer PCB layout workflows in `KiCad`
- **Firmware & Edge Intelligence:** Bare-metal peripheral timing, RTOS fundamentals, and lightweight anomaly detection for resource-constrained devices

---

## Engineering Interests & Education

- **Education:** B.E. Electronics and Communication Engineering (3rd Year) — **Velalar College of Engineering and Technology**, Tiruchengode, Tamil Nadu, India
- **Core Interests:** Embedded Systems, Firmware Engineering, Electronics, IoT, Edge AI, Robotics, Automation, Wireless Sensor Networks, and Cyber-Physical Systems

---

## Contact

- **Portfolio:** [guhan-portfolio-amber.vercel.app](https://guhan-portfolio-amber.vercel.app) ([Source Repository](https://github.com/guhan-star/guhan-portfolio))
- **LinkedIn:** [linkedin.com/in/guhan-k-628aa8331](https://www.linkedin.com/in/guhan-k-628aa8331/)
- **Email:** [guhank14@gmail.com](mailto:guhank14@gmail.com)
- **GitHub:** [github.com/guhan-star](https://github.com/guhan-star)
