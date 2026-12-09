<!-- ═══════════════════════════ HEADER ═══════════════════════════ -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f0c29,50:302b63,100:24c6dc&height=230&section=header&text=Aaron%20Alphons%20Thomas&fontSize=52&fontColor=ffffff&fontAlignY=36&desc=AI%2FML%20%E2%80%A2%20Computer%20Vision%20%E2%80%A2%20Embedded%20%26%20IoT%20%E2%80%A2%20Full-Stack&descSize=18&descAlignY=57&animation=twinkling" width="100%" alt="header"/>
</p>

<p align="center">
  <a href="https://aaronalphons.vercel.app"><img src="https://img.shields.io/badge/Portfolio-24c6dc?style=for-the-badge&logo=vercel&logoColor=black" alt="Portfolio"/></a>
  <a href="https://linkedin.com/in/aaron-alphons-thomas"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:aaronalphons14@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://instagram.com/aaronalphons_14"><img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"/></a>
  <a href="https://github.com/aaronalphons14"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=2800&pause=700&color=24C6DC&center=true&vCenter=true&width=700&height=45&lines=Integrated+M.Tech+Software+Engineering+%40+VIT+Vellore;AI%2FML+Intern+%40+Persistent+Systems;Published+patent+%E2%80%A2+8%C3%97+hackathon+podiums+%F0%9F%8F%86;I+turn+ideas+into+working+products+%F0%9F%9A%80" alt="Typing SVG"/>
</p>

```bash
$ whoami     → aaron-alphons-thomas
$ education  → integrated-m.tech software-engineering @ vit-vellore • cgpa 9.39
$ focus      → ai/ml • computer-vision • rag • embedded-iot • full-stack
$ stack      → python • java • typescript • fastapi • pytorch • yolov8 • esp32 • stm32
$ status     → online & building · open to SWE / AI-ML / embedded roles
```

<p align="center">
  <img src="https://img.shields.io/badge/CGPA-9.39-24c6dc?style=for-the-badge&logo=academia&logoColor=white"/>
  <img src="https://img.shields.io/badge/Patent-Published-7f5af0?style=for-the-badge&logo=bookstack&logoColor=white"/>
  <img src="https://img.shields.io/badge/Hackathons-8%C3%97%20Podium%20%2F%20Finalist-f59e0b?style=for-the-badge&logo=devpost&logoColor=white"/>
  <img src="https://img.shields.io/badge/Persistent%20Systems-AI%2FML%20Intern-fd5f07?style=for-the-badge&logo=persistent&logoColor=white"/>
  <img src="https://komarev.com/ghpvc/?username=aaronalphons14&label=Profile%20Views&color=302b63&style=for-the-badge" alt="views"/>
</p>

<!-- ═══════════════════════════ QUOTE ═══════════════════════════ -->
<h3 align="center">💭 Quote of the Moment</h3>
<p align="center"><sub>Changes on every visit, so refresh for a new one ✨</sub></p>
<p align="center">
  <img src="https://quotes-github-readme.vercel.app/api?type=horizontal&theme=tokyonight" alt="Random dev quote"/>
</p>

---

## 🧭 Engineering Domains

<table>
  <tr>
    <td align="center" width="25%">🧠<br/><b>AI / ML</b><br/><sub>Deep learning, cascades, GNNs, RAG, generative AI</sub></td>
    <td align="center" width="25%">👁️<br/><b>Computer Vision</b><br/><sub>YOLOv8, OpenCV, tracking, lane & speed analytics</sub></td>
    <td align="center" width="25%">🔌<br/><b>Embedded & IoT</b><br/><sub>STM32, ESP32, Raspberry Pi, sensors, OLED telemetry</sub></td>
    <td align="center" width="25%">🌐<br/><b>Full-Stack</b><br/><sub>FastAPI, Flask, React, Next.js, live dashboards</sub></td>
  </tr>
</table>

## 👨‍💻 About

I'm a fourth-year **Integrated M.Tech (Software Engineering)** student at **VIT Vellore** with a **CGPA of 9.39**. My strengths are AI/ML, Python and Java, and I have hands-on embedded experience on **STM32, Raspberry Pi and ESP32**.

- **What I build:** computer vision and ML systems (YOLOv8, OpenCV, RAG) and IoT solutions that connect sensors, firmware and web dashboards.
- **Track record:** published patent on earthquake and weather early warning, **2nd place at Megathon'26**, **Top 13 (All India) at SanDisk Cerebrum** and an AI/ML internship at **Persistent Systems**.
- **Looking for:** software engineering, AI/ML or embedded systems roles where I can turn ideas into working products.

---

## 🚀 Selected Projects

### 01. SanDisk Cerebrum: AI-Powered Die Yield Intelligence & Defect Detection
`Python · Machine Learning · 1D CNN · FastAPI · React` &nbsp; ![](https://img.shields.io/badge/🏆-Top%2013%20All%20India-f59e0b?style=flat-square)

- **Problem:** Running a deep model on every die is expensive, but most dies are easy to classify.
- **Solution:** A selective cascade that sends only uncertain dies onward. Model A (517 features) feeds a probability gate, then Model B (528 features) runs alongside an independent 1D CNN on 2,000 raw block-level readings, fused late (0.90 / 0.10).
- **Results:** On 40 unseen wafers (32,598 dies, zero wafer overlap): **87.67% precision, 0.8270 ROC-AUC, 0.5264 F1**, with **96.05% of secondary compute bypassed** and 740 fewer escalations than the previous candidate.

<details>
<summary><b>More details</b></summary>
<br/>
The final design was chosen through controlled experiments (stacking and ensembles were tested and rejected). It ships with a seven-module React/FastAPI platform for live inference and wafer maps.
</details>

### 02. RagUzhavan: Region-Aware Agricultural Intelligence Platform
`RAG · FastAPI · Flutter · Next.js · PostgreSQL · ChromaDB · ESP32` &nbsp; ![](https://img.shields.io/badge/🥈-Megathon'26%202nd%20Place-c0c0c0?style=flat-square)

- **Problem:** Farmers get generic crop advice that ignores their region and may rely on stale or borrowed data.
- **Solution:** A RAG platform built in 24 hours by a team of four. It gives evidence-grounded advice filtered by state, district and block, shows source provenance and data freshness, and answers "no current data" instead of borrowing another region's information.
- **My role:** owned the **IoT and telemetry subsystem**: an ESP32 with DHT, ultrasonic water-level, soil-moisture and LDR sensors and an OLED display, streaming live field readings to the dashboard.

<details>
<summary><b>More details</b></summary>
<br/>
Tamil/English voice interaction (speech-to-text, text-to-speech, on-device translation), numeric-value protection during translation and a low-bandwidth text interface.
</details>

### 03. Smart Traffic Monitoring System (Persistent Systems internship)
`Flask · Python · YOLOv8 · OpenCV · Google Maps API · JavaScript`

- **Problem:** City traffic needs live, per-vehicle insight rather than raw camera feeds.
- **Solution:** Detects and tracks multiple vehicle types with **95%+ accuracy**, with lane detection, lane-change alerts, live speed estimation and traffic-density classification (Low / Moderate / High / Severe).
- **Dashboard:** real-time charts, congestion zones with GPS routing and satellite overlays, CSV/PDF report export, and voice control with automatic weather announcements.

### 04. MineInnings: Satellite Intelligence for Mine Boundary Encroachment
`Python · Random Forest · Sentinel-2 · DEM · NDVI/NDWI` &nbsp; [![Repo](https://img.shields.io/badge/Repo-Earth--Miner-181717?style=flat-square&logo=github)](https://github.com/aaronalphons14/Earth-Miner)

- **Problem:** Illegal opencast mining outside lease boundaries is hard to detect and measure at scale.
- **Solution:** Dual-detector consensus: a Random Forest trained with spatial block cross-validation plus a spectral rule engine, with confidence reduced when they disagree.
- **Volume estimation:** reconstructs the pre-mining surface from the surrounding terrain (focal-mean / IDW) and subtracts it from the elevation model to estimate extracted volume (m³) and max depth, **with no historical baseline needed**.

### 05. NeuroChain: Cross-Domain Deep Learning for Industrial Fault Reasoning
`PyTorch · R-GCN · Transformer · GRU · FastAPI · React` &nbsp; [![Repo](https://img.shields.io/badge/Repo-Neurochain-181717?style=flat-square&logo=github)](https://github.com/aaronalphons14/Neurochain)

- **Problem:** A cascading failure in a plant triggers dozens of alarms that hide the real root cause.
- **Solution:** One multi-task model (R-GCN → topology-aware Transformer → GRU) trained on four real benchmarks: bearings (CWRU), a chemical process (TEP), a power grid (IEEE-39) and lithography.
- **Results:** **82.3% aggregate accuracy** on 593 held-out test samples, and **1.00 macro-F1** on CWRU and Litho.

<details>
<summary><b>More projects</b></summary>
<br/>

- **Journey360: AI-powered travel companion (SDG 11).** 🥉 3rd Prize, PEC Hacks 4.0. Itinerary planning, real-time safety alerts, weather, navigation, budgeting and multilingual help, plus a "Journey Impact Analyzer" for what-if questions. [Repo](https://github.com/aaronalphons14/Journey360-updated)
- **Smart Pantry Management System (IoT).** RFID, ultrasonic and vibration sensors track inventory in real time, with a live OLED display and a dashboard that recommends dishes from the available ingredients.
- **Ransomware Simulator (network security).** Demonstrates file encryption and decryption with automated corrupted-file detection and configurable auto-deletion.
- **Saarthi AI.** Multi-persona AI companion for students, families, seniors and entrepreneurs. [Repo](https://github.com/aaronalphons14/Saarthi-Ai)

</details>

---

## 💼 Experience

| Organization | Role | Period | Core Focus |
|---|---|---|---|
| **Persistent Systems** | AI/ML Intern (Remote) | May 2025 – Sept 2025 | YOLOv8 vehicle tracking, traffic analytics, real-time dashboards |
| **Larsen & Toubro (L&T)** | Technical Team (NDA project) | n/a | Code logic and workflow design |

## 📜 Research: Published Patent

> **Integrated Adaptive Weather and Earthquake Early Warning System Using Crowdsourced Sensor Data Validation and Multi-Tiered Alert Dissemination**
>
> - Validates sensor data with a **recursively updated per-device confidence score** that temporarily de-weights noisy sensors
> - Detects events through **spatial-temporal clustering** and issues multi-tier alerts to infrastructure, public apps and broadcast channels
> - Prototype: alerts within **2–3 seconds**, **85% accuracy** in identifying noisy sensors (Random Forest) and **40% fewer false positives**

## 🏆 Hackathons & Achievements

| Event | Result | Project |
|---|---|---|
| **SanDisk Cerebrum Hackathon**, Bengaluru | 🏅 Finalist, **Top 13 All India** (of ~1,300 teams, 4 rounds) | Die yield intelligence cascade |
| **Megathon'26: Fusion for Future**, Chennai | 🥈 **2nd Place** (800+ participants, 24 h) | RagUzhavan |
| **Impact-AI Hackathon**, St. Joseph's College (48 h) | 🥇 **Winner** (AI/ML) | |
| **Cyber-verse Hackathon**, VIT Vellore (36 h) | 🥈 **Runner-Up** | |
| **ARC Expo 2026**, VIT Vellore | 🥈 **2nd Place** | |
| **PEC Hacks 4.0** | 🥉 **3rd Prize**, Best Use of Actian VectorAI DB | Journey360 |
| **SRCAS Hackathon**, Coimbatore | 🎖️ 5th Place | |
| **Flipkart GRID 8.0** | ⚡ Semifinalist (3 coding rounds) | |

## 🎓 Certifications & Leadership

- 📘 **Generative AI Advanced Certificate**, IBM · **Project Management Certificate**, Google · **AWS Cloud Technical Certificate**
- 🏅 **VIT Merit Scholarship**: Merit Rank Holder, First Year (2023–24)
- 🎪 **Coordinator, Riviera (VIT)**: ran events, participant support and on-ground operations for the 4-day annual cultural fest

---

## 🛠️ Technical Stack

| Domain | Technologies |
|---|---|
| **Languages** | <img src="https://skillicons.dev/icons?i=py,java,c,cpp,js,ts,html,css,mysql&theme=dark" height="40"/> |
| **AI / ML & Vision** | <img src="https://skillicons.dev/icons?i=pytorch,tensorflow,opencv&theme=dark" height="40"/> &nbsp;YOLOv8 · RAG · Generative AI · scikit-learn · 1D CNN · Random Forest |
| **Backend & Web** | <img src="https://skillicons.dev/icons?i=fastapi,flask,react,nextjs,vite,tailwind,flutter&theme=dark" height="40"/> |
| **Data & Storage** | <img src="https://skillicons.dev/icons?i=postgres,sqlite,supabase&theme=dark" height="40"/> &nbsp;ChromaDB |
| **Embedded & IoT** | <img src="https://skillicons.dev/icons?i=arduino,raspberrypi&theme=dark" height="40"/> &nbsp;STM32 · ESP32 · RFID · DHT / Ultrasonic / Soil-Moisture sensors · OLED |
| **Cloud & Tools** | <img src="https://skillicons.dev/icons?i=git,github,docker,kubernetes,jenkins,aws,vercel,vscode&theme=dark" height="40"/> &nbsp;Google Maps API · Jira |

## 🔭 Currently Building

- 🟢 **ACTIVE:** NeuroChain, multi-hop causal reasoning across industrial telemetry graphs
- 🔵 **LEARNING:** deep learning, FastAPI backends, system design and scalable deployment

---

## 📊 GitHub Activity

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=aaronalphons14&theme=tokyonight" width="100%" alt="profile details"/>
</p>

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=aaronalphons14&theme=tokyonight" height="165" alt="stats"/>
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=aaronalphons14&theme=tokyonight" height="165" alt="languages"/>
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=aaronalphons14&theme=tokyonight&utcOffset=5.5" height="165" alt="productive time"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=aaronalphons14&theme=tokyonight&hide_border=true" alt="GitHub streak"/>
</p>

<h4 align="center">📅 365-Day Contribution Heatmap</h4>
<p align="center">
  <img src="https://ghchart.rshah.org/24c6dc/aaronalphons14" width="90%" alt="contribution heatmap"/>
</p>

<h4 align="center">🐍 Contribution Snake</h4>
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/aaronalphons14/aaronalphons14/output/github-contribution-grid-snake-dark.svg"/>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/aaronalphons14/aaronalphons14/output/github-contribution-grid-snake.svg"/>
    <img alt="contribution snake" src="https://raw.githubusercontent.com/aaronalphons14/aaronalphons14/output/github-contribution-grid-snake-dark.svg"/>
  </picture>
</p>

---

## 📫 Contact

I'm open to talking about **Software Engineering, AI/ML, Computer Vision and Embedded/IoT** opportunities.

<p align="center">
  <a href="https://aaronalphons.vercel.app"><img src="https://img.shields.io/badge/Explore%20my%20Portfolio-302b63?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"/></a>
  <a href="mailto:aaronalphons14@gmail.com"><img src="https://img.shields.io/badge/aaronalphons14%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://linkedin.com/in/aaron-alphons-thomas"><img src="https://img.shields.io/badge/Let's%20Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=15&duration=4000&pause=1000&color=A78BFA&center=true&vCenter=true&width=600&lines=Aaron+Alphons+Thomas+%E2%80%A2+Integrated+M.Tech+SE+%40+VIT+Vellore;Thanks+for+visiting!+%E2%AD%90+a+repo+if+you+like+it" alt="footer typing"/>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:24c6dc,50:302b63,100:0f0c29&height=120&section=footer" width="100%" alt="footer"/>
</p>
