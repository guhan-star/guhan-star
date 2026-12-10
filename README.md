![Guhan K — Embedded Systems and IoT Engineering Workstation Header](./assets/workstation-header.svg)

> *Bridging hardware and software through practical embedded systems, wireless sensor networks, and edge intelligence.*

**Quick Links:** [Portfolio](https://guhan-portfolio-amber.vercel.app) · [LinkedIn](https://www.linkedin.com/in/guhan-k-628aa8331/) · [Email](mailto:guhank14@gmail.com) · [GitHub](https://github.com/guhan-star)

---

## About the Engineer

I am a third-year **B.E. Electronics and Communication Engineering** student at **Velalar College of Engineering and Technology** (Erode, Tamil Nadu, India), working toward a career as an **Embedded Systems Engineer**.

My engineering focus sits at the boundary between physical hardware and software systems—interfacing microcontrollers and sensors, designing wireless communication links, and building the local or cloud software needed to monitor and interpret real-world data. Rather than treating hardware and software as separate tracks, I learn through end-to-end prototypes that connect benchtop electronics to practical firmware, network services, and user interfaces.

![Four-layer Embedded Systems Engineering Stack](./assets/lab-architecture.svg)

---

## Current Engineering Focus

### Active Development & Ongoing Learning
- **Embedded Firmware & Hardware Prototyping:** Strengthening microcontroller firmware design, sensor interfacing, and schematic/PCB workflows in KiCad using ESP32 and Arduino platforms.
- **Cloud-Only AI & Lightweight Desktop Client (`J.A.R.V.I.S.`):** Refactoring toward a clear split where heavy AI reasoning and orchestration live in the cloud while the Windows client stays lightweight for local interaction and approved laptop operations.
- **Electronics Lab Tooling (`Component Logger`):** Maintaining and refining a full-stack inventory, custody tracking, and BOM-sharing web application for student and lab component management.

### Completed Prototypes & Academic Pipelines
- **Sub-GHz LoRa Sensor Network (`Project E.C.H.O.`):** Built a three-node ESP32 + SX1278 LoRa (433 MHz) environmental and motion monitoring prototype with local Wi-Fi AP dashboards.
- **IoT Network Security (`IoT Sentinel`):** Built a hackathon prototype combining Scapy packet capture, an XGBoost classifier trained on the IoT23 dataset, and a Flask monitoring dashboard.
- **Industrial & Energy Analytics:** Completed end-to-end ML workflows and Streamlit dashboards for semiconductor wafer defect prediction (`UCI SECOM`) and electricity demand forecasting (`UCI Tetouan City`).

---

## Technical Domains

- **Programming:** `C`, `C++`, `Python`, `TypeScript`, `JavaScript`, `HTML5`, `CSS3`
- **Microcontrollers & Embedded Platforms:** `ESP32`, `ESP32-S3`, `Arduino`
- **Electronics & PCB Design:** `KiCad` (schematics and layout), benchtop circuit prototyping, sensor bring-up
- **Sensors & Communication:** `MPU6050` (accelerometer/gyroscope), `DHT11` (temperature/humidity), `SX1278 LoRa (433 MHz)`, Wi-Fi AP & embedded web servers
- **IoT & Networking:** Peer-to-peer/broadcast LoRa telemetry, WebSockets, Windows Named Pipe IPC, packet capture with `Scapy`, TCP socket scanning
- **Software & AI Tools:** `React`, `Next.js`, `Electron`, `Vite`, `Flask`, `FastAPI`, `Streamlit`, `scikit-learn`, `XGBoost`, `pandas`, `PostgreSQL (Prisma)`, `Tailwind CSS`
- **Development Environment:** `Git`, `GitHub`, `VS Code`, `MATLAB`, `Vercel`, `Supabase`, `pytest`

---

## Featured Engineering Projects

Projects are ordered by relevance to **Embedded Systems, IoT, Hardware Tooling, and Systems Engineering**.

### 1. Project E.C.H.O. — Distributed ESP32 & LoRa Monitoring Network

- **Problem Addressed:** Providing environmental and motion visibility across distributed sensor points without depending on cellular coverage or existing Wi-Fi infrastructure.
- **Engineering Approach:** Designed a three-node (`Node A`, `Node B`, `Node C`) wireless sensor network using identical radio configurations on 433 MHz LoRa. Each node samples local sensors, broadcasts formatted telemetry (`<ID>:<accel>,<tilt>,<temp>,<humidity>`), listens for sibling nodes, and serves a local Wi-Fi Access Point dashboard.
- **Hardware & Software Technologies:** ESP32, SX1278 LoRa (433 MHz), MPU6050, DHT11, C++ / Arduino, embedded Wi-Fi web server.
- **Implemented Capabilities:**
  - Real-time local sensing of acceleration magnitude, tilt angle, temperature, and humidity.
  - Direct peer-to-peer / broadcast LoRa packet exchange between Nodes A, B, and C.
  - Local heartbeat LED, danger-threshold alert LED, and auto-refreshing browser dashboard per node.
  - *Scope note:* Current firmware implements direct peer/broadcast communication; multi-hop packet forwarding and dynamic mesh routing are documented as future work, not implemented features.
- **Current Status:** Prototype / Educational Project.
- **Links:** [Repository](https://github.com/guhan-star/Project-ECHO) · [Project Documentation](https://github.com/guhan-star/Project-ECHO/blob/main/Project-ECHO-README.md)

---

### 2. IoT Sentinel — Network Botnet Detection Prototype

- **Problem Addressed:** Detecting anomalous and botnet-like traffic generated by compromised IoT devices on a local network before attacks propagate.
- **Engineering Approach:** Split the system into a packet-capturing dashboard service (`dashboard/`) and an ML inference service (`ai_brain/`). Live network packets are captured with Scapy, converted into behavioral flow features (such as packet rates and byte ratios), and scored by a trained classifier.
- **Hardware & Software Technologies:** Python, `XGBoost`, `scikit-learn`, `Scapy`, `Flask`, `pandas`, `matplotlib`, HTML/JavaScript.
- **Implemented Capabilities:**
  - XGBoost model training pipeline (`trainer.py`) using the IoT23 dataset.
  - Live Scapy traffic capture (`sniffer.py`), Flask prediction API, CSV logging, and web alert dashboard (`dashboard.html`).
  - Basic heuristic indicators (TTL checks and latency estimates) displayed as supporting forensic context; these are prototype-level signals rather than production-grade attribution.
- **Current Status:** Hackathon Prototype.
- **Links:** [Repository](https://github.com/guhan-star/Iot-Sentinal)

---

### 3. DeepSea Border Security System — Maritime Monitoring Frontend

- **Problem Addressed:** Improving situational awareness for coastal monitoring and helping fishing vessels recognize proximity to maritime borders and restricted zones.
- **Engineering Approach:** Built a browser-based Coast Guard surveillance interface and companion vessel display prototype to visualize zone boundaries, simulated vessel telemetry, and power-state transitions.
- **Hardware & Software Technologies:** HTML5, CSS3, JavaScript (interactive SVG maritime map and client-side state simulation).
- **Implemented Capabilities:**
  - Interactive SVG map displaying Safe, Border, and Restricted zones, vessel markers, and distance-to-border views.
  - Simulated vessel activity logs (`NORMAL`, `POWER_CUT`, `SOS`, `FISHING_START`), alert feed, and `MAIN` / `SECONDARY` power-source indicators.
  - *Hardware vs. simulation distinction:* The web dashboard and vessel display UI are implemented in frontend code; GPS receivers, deep-sea radio links, and internal backup battery hardware are simulated/proposed integrations rather than connected physical hardware.
- **Current Status:** Frontend Prototype.
- **Links:** [Repository](https://github.com/guhan-star/DeepSea-Border-Security-System)

---

### 4. Component Logger — Electronics Inventory & Custody Platform

- **Problem Addressed:** Tracking electronic components, stock quantities, borrowed parts, and procurement receipts across student hardware projects and lab workbenches.
- **Engineering Approach:** Built a full-stack web application with atomic database transactions for stock/custody updates, token-hashed authentication, distributed rate limiting, and snapshot-based Bill of Materials (BOM) sharing.
- **Hardware & Software Technologies:** Next.js 16, React 19, TypeScript, Tailwind CSS v4, PostgreSQL (Supabase), Prisma ORM, Upstash Redis, Resend.
- **Implemented Capabilities:**
  - Component inventory management with atomic lending/return custody tracking (`/loans`).
  - Receipt review staging and batch commit workflow (`/receipt-review`) for JPEG, PNG, WebP, and PDF invoices.
  - Collaborative project BOM sharing (up to 6 members) with field-level privacy controls.
- **Current Status:** Active Web Application (deployed on Vercel).
- **Links:** [Repository](https://github.com/guhan-star/Component-Logger) · [Live Application](https://component-logger.vercel.app)

---

### 5. J.A.R.V.I.S. Desktop — Cloud-AI Protocol & Lightweight Windows Client

- **Problem Addressed:** Designing a responsive Windows desktop assistant without running heavy AI reasoning or orchestration models locally on the user's laptop.
- **Engineering Approach:** Follows a **cloud-only AI direction** where heavy AI reasoning, multi-agent planning, and long-term memory belong in the cloud, while the Windows machine runs a lightweight local client for HUD interaction, audio/visual feedback, and approved laptop operations.
- **Hardware & Software Technologies:** Electron, React, TypeScript, Vite, Node.js, Windows Named Pipes, DPAPI `safeStorage`, Gemini API integration.
- **Implemented Capabilities:**
  - Electron + React HUD with live OS CPU/RAM telemetry (`os` bindings) and DPAPI credential storage.
  - Unprivileged Windows background agent runtime supervised over an authenticated Windows Named Pipe.
  - Typed `CloudEnvelope` WebSocket protocol (`cloudProtocol/`) verified locally with mock transport tests.
  - *Scope note:* The external cloud AI backend server is not yet deployed; cloud protocol behavior is currently verified against local mock transports.
- **Current Status:** Active Development (local client and protocol verified; cloud backend pending).
- **Links:** [Repository](https://github.com/guhan-star/J.A.R.V.I.S) · [Cloud Protocol Docs](https://github.com/guhan-star/J.A.R.V.I.S/blob/main/docs/CLOUD_PROTOCOL.md) · [Windows Agent Docs](https://github.com/guhan-star/J.A.R.V.I.S/blob/main/docs/WINDOWS_AGENT.md)

---

## Applied Software & Analytics Projects

### Smart Manufacturing Predictive Quality Analytics
- **Dataset & Workflow:** Uses the official **UCI SECOM** semiconductor manufacturing dataset across a 4-phase pipeline: SHA-256 data audit, fit/transform cleaning and BH-FDR statistical testing, chronological Train/Validation/Test modeling (`Dummy_Majority`, `LogisticRegression`, `RandomForest`, `HistGradientBoosting`), and an interactive Streamlit dashboard.
- **Technologies:** Python, `scikit-learn`, `pandas`, `Streamlit`, `pytest`, GitHub Actions CI.
- **Status:** Completed Phases 1–4 (academic/portfolio ML pipeline with automated tests; not deployed in a factory environment).
- **Link:** [guhan-star/smart-manufacturing-predictive-quality-analytics](https://github.com/guhan-star/smart-manufacturing-predictive-quality-analytics)

### Smart Energy Analytics
- **Dataset & Workflow:** Uses the **UCI Tetouan City** power consumption dataset (`52,416` 10-minute observations) for data cleaning, causal feature engineering, chronological train/validation/test forecasting, and an interactive Streamlit monitoring dashboard.
- **Technologies:** Python, `scikit-learn`, `pandas`, `Streamlit`, Jupyter Notebooks.
- **Status:** Completed Team 4 ML pipeline and local Streamlit dashboard (academic project).
- **Link:** [guhan-star/smart-energy-analytics](https://github.com/guhan-star/smart-energy-analytics)

### PyScan Port Scanner
- **Scope & Limitations:** A minimal, concurrent Python TCP port scanner using only the standard library. Currently hardcoded to scan well-known IPv4 TCP ports **`1–1024`** on **`127.0.0.1`** with a `0.5s` socket timeout. Intended strictly for authorized local diagnostics and educational networking study.
- **Technologies:** Python 3.8+ (standard library `socket` and threading).
- **Status:** Completed CLI Utility.
- **Link:** [guhan-star/pyscan-port-scanner](https://github.com/guhan-star/pyscan-port-scanner)

---

## Technical Interests

- **Embedded Systems & Firmware:** Bare-metal and RTOS fundamentals, peripheral drivers, and deterministic sensor acquisition.
- **Edge AI & Intelligent Devices:** Bringing lightweight anomaly detection and inference closer to microcontrollers and local gateways.
- **Wireless Sensor Networks & Industrial IoT:** Sub-GHz LoRa links, telemetry protocols, and reliable sensor-to-cloud pipelines.
- **Robotics, Automation & Cyber-Physical Systems:** Closed-loop sensing, actuation, and real-time hardware-software feedback.
- **Electronics & PCB Prototyping:** Schematic design, KiCad PCB layout, and hardware bring-up.

---

## Contact

- **Portfolio:** [guhan-portfolio-amber.vercel.app](https://guhan-portfolio-amber.vercel.app) ([Source Repository](https://github.com/guhan-star/guhan-portfolio))
- **LinkedIn:** [linkedin.com/in/guhan-k-628aa8331](https://www.linkedin.com/in/guhan-k-628aa8331/)
- **Email:** [guhank14@gmail.com](mailto:guhank14@gmail.com)
- **GitHub:** [github.com/guhan-star](https://github.com/guhan-star)
