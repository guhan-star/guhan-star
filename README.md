![Guhan K — Embedded Systems and IoT Engineering Workstation Header](./assets/workstation-header.svg)

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3200&pause=1000&color=00D1FF&center=true&vCenter=true&width=680&lines=Embedded+Systems+%26+Firmware+Engineering;IoT+Sensor+Networks+%26+Hardware+Integration;Connecting+Microcontrollers%2C+Protocols+%26+Edge+AI" alt="Typing animation: Embedded Systems and Firmware Engineering, IoT Sensor Networks and Hardware Integration, Connecting Microcontrollers, Protocols and Edge AI" />
</p>

<p align="center">
  <a href="https://github.com/guhan-star"><img src="https://img.shields.io/badge/GitHub-guhan--star-0B1221?style=flat-square&logo=github&logoColor=00D1FF" alt="GitHub Profile" /></a>
  <a href="https://guhan-portfolio-amber.vercel.app"><img src="https://img.shields.io/badge/Portfolio-guhan--portfolio-0B1221?style=flat-square&logo=vercel&logoColor=00D1FF" alt="Portfolio Website" /></a>
  <a href="https://www.linkedin.com/in/guhan-k-628aa8331/"><img src="https://img.shields.io/badge/LinkedIn-Guhan%20K-0B1221?style=flat-square&logo=linkedin&logoColor=3B82F6" alt="LinkedIn Profile" /></a>
  <a href="mailto:guhank14@gmail.com"><img src="https://img.shields.io/badge/Email-guhank14%40gmail.com-0B1221?style=flat-square&logo=gmail&logoColor=F59E0B" alt="Email Guhan K" /></a>
</p>

---

## About Me

I am a third-year **B.E. Electronics and Communication Engineering** student at **Velalar College of Engineering and Technology** (Tiruchengode, Tamil Nadu, India), focused on building practical skills in **embedded systems, firmware engineering, IoT, and hardware-software integration**.

My work centers on connecting physical electronics—microcontrollers, sensors, and sub-GHz/wireless radios—with reliable firmware and supporting software systems. I am aiming for a career in **firmware engineering**, with a long-term goal of combining hands-on technical engineering with engineering management.

---

## Education

| Degree | Institution | Department | Current Academic Status |
| :--- | :--- | :--- | :--- |
| B.E. | Velalar College of Engineering and Technology | Electronics and Communication Engineering | Third Year (Ongoing) |

---

## Engineering Command Panel

```text
+-----------------------------------------------------------------------------------+
|  ENGINEERING DOMAINS // HARDWARE-TO-SOFTWARE WORKFLOW                             |
+-----------------------------------------------------------------------------------+
|  [01] EMBEDDED SYSTEMS     : ESP32, ESP32-S3, Arduino, GPIO, sensor interfacing   |
|  [02] FIRMWARE DEVELOPMENT : C/C++ polling, thresholds, LED & serial diagnostics  |
|  [03] IOT & PROTOCOLS      : 433 MHz LoRa (SX1278), SPI, I2C, Wi-Fi AP, WebSocket |
|  [04] EDGE AI & ANALYTICS  : XGBoost, scikit-learn, anomaly & predictive models   |
|  [05] SOFTWARE DEVELOPMENT : Python, TypeScript, Next.js, Electron, Flask, PySide6|
|  [06] HARDWARE INTEGRATION : MPU6050, DHT11, HC-SR04, RFID, KiCad (learning)      |
+-----------------------------------------------------------------------------------+
```

---

## Technical Skills Matrix

| Category | Demonstrated in Projects | Currently Learning |
| :--- | :--- | :--- |
| **Programming Languages** | `C`, `C++`, `Python`, `TypeScript`, `JavaScript`, `HTML5`, `CSS3` | Deeper Embedded C/C++ patterns |
| **Microcontrollers & Embedded Platforms** | `ESP32`, `ESP32-S3`, `Arduino` | Peripheral timing & low-power modes |
| **Communication Protocols** | `433 MHz LoRa (SX1278)`, `SPI`, `I2C`, `Wi-Fi AP`, `WebSockets`, `Named Pipes` | `UART`, `MQTT`, multi-hop routing concepts |
| **RTOS & Embedded Software** | Sensor polling loops, threshold alerting, embedded HTTP dashboards | RTOS task scheduling & synchronization fundamentals |
| **Hardware Design & PCB Tools** | Benchtop sensor bring-up (`MPU6050`, `DHT11`, `HC-SR04`, `IR`, `RFID`) | `KiCad` schematic capture & PCB layout |
| **Software Development** | `React`, `Next.js`, `Electron`, `PySide6`, `Flask`, `FastAPI`, `Streamlit`, `XGBoost`, `scikit-learn` | Edge AI optimization for constrained devices |
| **Databases & Development Tools** | `PostgreSQL (Prisma)`, `SQLite`, `Supabase`, `Upstash Redis`, `Git`, `GitHub`, `VS Code`, `MATLAB`, `pytest` | CI/CD & automated repository checks |

---

## Featured Projects

### Embedded Systems and IoT

#### [Project E.C.H.O.](https://github.com/guhan-star/Project-ECHO) · [Documentation](https://github.com/guhan-star/Project-ECHO/blob/main/Project-ECHO-README.md)
- **Purpose:** Distributed environmental and motion monitoring across three sensor nodes without relying on internet or cellular infrastructure.
- **Technologies:** `ESP32`, `SX1278 LoRa (433 MHz)`, `MPU6050`, `DHT11`, `C++ / Arduino`, embedded Wi-Fi AP web server.
- **Implemented Features:** Local vibration/tilt and temperature/humidity sensing; direct peer-to-peer/broadcast LoRa packet exchange between Nodes A, B, and C; heartbeat/alert LEDs and per-node browser dashboards. *Scope note: current firmware implements direct peer/broadcast communication; multi-hop mesh routing is planned future work.*
- **Status:** Prototype / Educational Project.

#### [IoT Sentinel](https://github.com/guhan-star/Iot-Sentinal)
- **Purpose:** Real-time detection of anomalous and botnet-like traffic on local IoT networks.
- **Technologies:** `Python`, `XGBoost`, `scikit-learn`, `Scapy`, `Flask`, `pandas`, `HTML/JavaScript`.
- **Implemented Features:** XGBoost model trained on the IoT23 dataset (`ai_brain/`), live Scapy packet capture (`sniffer.py`), Flask prediction API, CSV logging, and alert dashboard (`dashboard.html`) with basic TTL/latency heuristic context. *Scope note: hackathon prototype, not production-grade security detection.*
- **Status:** Hackathon Prototype (KIT Hackathon).

#### [DeepSea Border Security System](https://github.com/guhan-star/DeepSea-Border-Security-System)
- **Purpose:** Maritime zone awareness and border-proximity alerting interface for coastal monitoring and fishing vessels.
- **Technologies:** `HTML5`, `CSS3`, `JavaScript` (interactive SVG zone map and client-side simulation).
- **Implemented Features:** Interactive SVG map with Safe, Border, and Restricted zones, simulated vessel logs (`NORMAL`, `POWER_CUT`, `SOS`, `FISHING_START`), and `MAIN`/`SECONDARY` power indicators. *Scope note: web UI and telemetry are simulated in frontend code; physical GPS, deep-sea radio, and backup battery hardware are not integrated.*
- **Status:** Frontend Prototype (24-Hour Hackathon).

---

### Intelligent Systems and Automation

#### [J.A.R.V.I.S.](https://github.com/guhan-star/J.A.R.V.I.S) · [Cloud Protocol](https://github.com/guhan-star/J.A.R.V.I.S/blob/main/docs/CLOUD_PROTOCOL.md) · [Windows Agent](https://github.com/guhan-star/J.A.R.V.I.S/blob/main/docs/WINDOWS_AGENT.md)
- **Purpose:** Responsive desktop AI assistant separating heavy cloud-side AI orchestration from a lightweight Windows client.
- **Technologies:** `Electron`, `React`, `TypeScript`, `Vite`, `Node.js`, Windows Named Pipes, DPAPI `safeStorage`, `Gemini API`.
- **Implemented Features:** Cloud-only AI direction where reasoning belongs in the cloud while the Windows client handles the Electron/React HUD, live OS CPU/RAM telemetry, DPAPI credential storage, unprivileged background agent worker over Named Pipes, and typed `CloudEnvelope` WebSocket protocol verified locally with mock transports. *Scope note: external cloud backend server is not yet deployed.*
- **Status:** Active Development.

---

### Hardware Engineering Tools

#### [Component Logger](https://github.com/guhan-star/Component-Logger) · [Live App](https://component-logger.vercel.app)
- **Purpose:** Inventory, lending custody, receipt staging, and Bill of Materials (BOM) tracking for electronics labs and hardware projects.
- **Technologies:** `Next.js 16`, `React 19`, `TypeScript`, `Tailwind CSS v4`, `PostgreSQL (Supabase)`, `Prisma ORM`, `Upstash Redis`, `Resend`.
- **Implemented Features:** Atomic stock and custody lending/return workflows (`/loans`), receipt review staging (`/receipt-review`), collaborative BOM sharing (up to 6 members), and field-level privacy controls.
- **Status:** Active Web Application (deployed on Vercel).

---

### Personal Software Projects

*Independent personal software projects built outside academic coursework:*

| Project | Purpose | Main Technologies | Key Implemented Features | Status |
| :--- | :--- | :--- | :--- | :--- |
| **[FilePilot](https://github.com/guhan-star/FilePilot)** | Offline Windows file manager & storage intelligence tool | `Python`, `PySide6`, `SQLite`, Inno Setup | Multi-tab thumbnail explorer, SHA-256 Duplicate Finder, Storage Analyzer, Bulk Rename, Smart Organizer with dry-run preview | Released (`v1.1.0` desktop & portable builds) |
| **[Personal Hub](https://github.com/guhan-star/Personal-Hub)** · [Live](https://personal-hub-sage.vercel.app) | Unified personal productivity & finance manager | `TypeScript`, `React`, `Vite`, `Supabase`, `Tailwind CSS`, `Capacitor` | Double-entry ledger (integer Paise arithmetic), BrainVault knowledge capture, Task Manager, Calendar, PWA/Android support | Active Web/PWA Application |
| **[Stark Industries Warehouse](https://github.com/guhan-star/stark-industries-warehouse)** | Local-first electronics inventory control app | `HTML`, `JavaScript`, `localStorage`, `Supabase` (optional), `SQLite/PostgreSQL` schemas | Offline inventory tracking, Borrowed/Lent conditional custody fields, custom dropdowns, CSV/XLSX import & export | Complete Local-First App |

---

### Analytics and Other Software Projects

| Project | Purpose & Dataset | Main Technologies | Implemented Scope & Status |
| :--- | :--- | :--- | :--- |
| **[Smart Manufacturing Predictive Quality Analytics](https://github.com/guhan-star/smart-manufacturing-predictive-quality-analytics)** | Semiconductor wafer defect prediction (`UCI SECOM` dataset) | `Python`, `scikit-learn`, `pandas`, `Streamlit`, `pytest`, GitHub Actions | 4-phase ML pipeline (audit, cleaning, chronological modeling, Streamlit dashboard); academic project, not deployed in a factory |
| **[Smart Energy Analytics](https://github.com/guhan-star/smart-energy-analytics)** | Electricity demand forecasting (`UCI Tetouan City` dataset, 52,416 rows) | `Python`, `scikit-learn`, `pandas`, `Streamlit`, `Jupyter` | Data cleaning, causal feature engineering, forecasting models, and local Streamlit dashboard; academic Team 4 project |
| **[PyScan Port Scanner](https://github.com/guhan-star/pyscan-port-scanner)** | Concurrent local TCP port diagnostic utility | `Python 3.8+` (`socket`, `threading`) | Hardcoded to scan IPv4 TCP ports `1–1024` on `127.0.0.1` (`0.5s` timeout); strictly for authorized local diagnostics |

---

## Architecture Showcase

![Four-layer Embedded Systems Engineering Stack](./assets/lab-architecture.svg)

Across my embedded and connected-device projects, the workflow follows four layers: **Physical & Sensing** (`KiCad`, sensors, benchtop bring-up) → **Embedded & Firmware** (`ESP32`/`Arduino`, `C`/`C++`) → **Connectivity & IPC** (`LoRa`, `Wi-Fi`, `WebSockets`, `Named Pipes`) → **Edge, Cloud & UI** (`Python`, `XGBoost`, `Flask`/`FastAPI`, `Next.js`/`Electron`).

---

## Current Engineering Focus

- Strengthening **Embedded C/C++** firmware structure, timing, and peripheral interfacing on **ESP32** and **Arduino**.
- Practicing **RTOS concepts** (tasks, queues, synchronization) and **communication protocols** (`SPI`, `I2C`, `UART`, `LoRa`).
- Developing **KiCad** schematic capture and PCB layout skills alongside **hardware-software integration** projects.

---

## Learning Roadmap

- **Current Learning:** Embedded C/C++ firmware patterns, KiCad PCB design, RTOS fundamentals, and cloud-client separation in `J.A.R.V.I.S.`.
- **Next Technical Goals:** Build custom sensor-node PCBs in KiCad, implement multi-hop/acknowledged LoRa telemetry, and explore lightweight Edge AI inference.
- **Long-Term Engineering Direction:** Grow into a **Firmware Engineer** capable of owning hardware-software bring-up and eventually bridging technical engineering with engineering management.

---

## Achievements and Activities

- **Leadership:** Office Bearer, **IETE Student Forum** — Velalar College of Engineering and Technology.
- **Hackathons & Technical Events:** KIT Hackathon (`IoT Sentinel`), 24-Hour Hackathon (`DeepSea Border Security System`), **Prathiyogitha Volume 2** (IEEE Communications Society · KEC Student Branch, Jan 2026), and **KANAM '26** — CodeRush & InnoPapers (Dr. N.G.P. Institute of Technology, Jan 2026).
- **Technical Workshops:** 3-Day Drone Workshop (*Build Your First Drone*, VCET Aviation & Robotics Club, Aug 2026), 9-Day Advanced Robotics Workshop, and 2-Day Self-Driving Car Masterclass (Pantech.ai & Warriors Way, Mar 2026).
- **Verified Certifications & Simulations:** Siemens Operations Industrial Engineer Job Simulation (Forage, Aug 2026); HP LIFE (*AI for Beginners*, *Effective Presentations*, 2026); LetsUpgrade (*Git & GitHub*, *Java*, *HTML & CSS* Bootcamps, 2026).

---

## GitHub Statistics

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=guhan-star&theme=tokyonight" alt="Guhan K GitHub Profile Stats" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=guhan-star&theme=tokyonight" alt="Guhan K Most Used Languages by Repository" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=guhan-star&theme=tokyonight&hide_border=true" alt="Guhan K GitHub Contribution Streak" />
</p>

### Automated Repository Activity

<!-- PROFILE-ACTIVITY:START -->
_Updated automatically by `.github/workflows/profile-metrics.yml`._

| Repository | Primary Language | Last Updated (UTC) |
| :--- | :--- | :--- |
| [guhan-star/Arc-Cast](https://github.com/guhan-star/Arc-Cast) | — | 2026-12-31 |
| [guhan-star/FOGBLOCK](https://github.com/guhan-star/FOGBLOCK) | Python | 2026-12-31 |
| [guhan-star/FilePilot](https://github.com/guhan-star/FilePilot) | Python | 2026-12-16 |
| [guhan-star/Personal-Hub](https://github.com/guhan-star/Personal-Hub) | TypeScript | 2026-11-24 |
| [guhan-star/J.A.R.V.I.S](https://github.com/guhan-star/J.A.R.V.I.S) | TypeScript | 2026-12-10 |
| [guhan-star/smart-manufacturing-predictive-quality-analytics](https://github.com/guhan-star/smart-manufacturing-predictive-quality-analytics) | Jupyter Notebook | 2026-11-12 |
<!-- PROFILE-ACTIVITY:END -->

---

## Contact

- **Portfolio:** [guhan-portfolio-amber.vercel.app](https://guhan-portfolio-amber.vercel.app) ([Source](https://github.com/guhan-star/guhan-portfolio))
- **LinkedIn:** [linkedin.com/in/guhan-k-628aa8331](https://www.linkedin.com/in/guhan-k-628aa8331/)
- **Email:** [guhank14@gmail.com](mailto:guhank14@gmail.com)
- **GitHub:** [github.com/guhan-star](https://github.com/guhan-star)

---

*Guhan K · Tiruchengode, Tamil Nadu, India · Embedded Systems, Firmware & IoT*
