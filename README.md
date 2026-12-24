<div align="center">

<!-- Project Header Banner -->
<img src="banner.jpg" alt="Smart Waste Management Banner" width="100%" />

<!-- Animated Typing Subtitle -->
<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=600&size=20&pause=1000&color=00B894&center=true&vCenter=true&width=650&lines=Real-Time+IoT+Waste+Analytics+Dashboard;Modeled+on+Nagpur+Municipal+Corporation+(NMC);5+Zones+%E2%80%A2+50+Smart+Bins+%E2%80%A2+Random+Forest+ML" alt="Typing SVG" />

<br/>

<!-- Tech Stack Badges -->
<p>
  <img src="https://img.shields.io/badge/PYTHON-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/FLASK-3.0-000000?style=for-the-badge&logo=flask&logoColor=white" />
  <img src="https://img.shields.io/badge/SQLITE-003B57?style=for-the-badge&logo=sqlite&logoColor=white" />
  <img src="https://img.shields.io/badge/SCIKIT--LEARN-1.5-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/CHART.JS-4.4-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/LEAFLET-1.9-199900?style=for-the-badge&logo=leaflet&logoColor=white" />
</p>

<!-- Status Badges -->
<p>
  <img src="https://img.shields.io/badge/status-active-00B894?style=flat-square" />
  <img src="https://img.shields.io/badge/license-educational-0984E3?style=flat-square" />
  <img src="https://img.shields.io/badge/made%20with-%E2%9D%A4-e74c3c?style=flat-square" />
</p>

<!-- Quick Links -->
<p>
  <a href="#-features">✨ Features</a> ·
  <a href="#-architecture">🏗️ Architecture</a> ·
  <a href="#-ml-forecasting">🤖 ML</a> ·
  <a href="#-quick-start">🚀 Quick Start</a> ·
  <a href="#-api-reference">🔌 API</a>
</p>

</div>

---

## 📖 About

**Smart Waste Management System** is a web dashboard that helps a city monitor its waste bins in real time. Sensors (simulated here) report how full each bin is, the system raises alerts before bins overflow, tracks collection trips, shows every bin on a live map, and uses machine learning to predict how full each zone will be over the next 7 days.

It is modelled on **5 zones of Nagpur** with **50 smart bins**, **30 days of historical data**, and a background simulator that keeps the data alive.

> 🗑️ **50 smart bins** · 📍 **5 city zones** · ⏱️ **30 s sensor refresh** · 🔮 **7-day forecast**

---

## ✨ Features

| Feature | Description |
| :--- | :--- |
| 📊 **Live Dashboard** | Instant KPIs: total bins, overflow & critical bins, average fill level, efficiency, open alerts, and today's collections. |
| 🗺️ **Interactive Map** | Every bin plotted on a Leaflet map, colour-coded by fill level: 🟢 under 50% · 🟠 50–80% · 🔴 over 80%. |
| 📍 **Zone Analysis** | Compare all 5 zones by average fill, peak fill, overflow count, and efficiency. |
| 🚨 **Smart Alerts** | `HIGH_FILL` and `OVERFLOW` alerts are raised automatically and auto-resolve once the bin is emptied. Staff can also resolve them manually. |
| 🚛 **Collection Log** | Paginated history of which vehicle and driver collected how many kg from which bin. |
| 🤖 **ML Forecasting** | Random Forest predicts the next 7 days of fill levels per zone, shown on a trend chart. |
| 🔐 **Role-Based Access** | Three roles: `admin`, `supervisor`, `viewer`. Only admin/supervisor can resolve alerts or trigger a simulation tick. |
| ⬇️ **CSV Export + 📡 IoT Simulator** | Download bin status and collection history as CSV. A background thread generates fresh sensor readings every 30 seconds. |

---

## 🖼️ Preview

*Login portal with demo accounts · dark, responsive UI*

> 💡 **Add your own screenshots:** run the app, take screenshots of the Dashboard, Live Map and Reports pages, save them in `assets/` and add them here with:
> `<img src="assets/dashboard.png" width="85%" />`

---

## 🏗️ Architecture

```mermaid
flowchart LR
    A[📡 IoT Simulator<br/>simulator.py] --> B[(🗄️ SQLite DB<br/>waste_mgmt.db)]
    B --> C[🐍 Flask Backend<br/>app.py]
    B --> D[🤖 ML Model<br/>ml_model.py]
    D --> C
    C --> E[🎨 Dashboard UI<br/>Chart.js + Leaflet.js]

    flowchart TD
    S[Sensor Tick / Reading] --> DB[(Insert into bin_status)]
    DB --> CHK{Fill Level?}
    CHK -->|>= 80%| OV[Raise OVERFLOW Alert]
    CHK -->|50% - 79%| HF[Raise HIGH_FILL Alert]
    CHK -->|< 50%| OK[Auto-Resolve Open Alerts]

   smart-waste/
├── 📄 app.py             # Flask app: routes, auth, REST APIs, CSV export
├── 🗄️ database.py        # SQLite schema + seed data
├── 🤖 ml_model.py        # Feature engineering + Random Forest forecast
├── 📡 simulator.py       # Background IoT sensor simulator
├── 📦 requirements.txt   # Python dependencies
├── 🎨 templates/         # login, dashboard, map, zones, alerts, collection, reports, features
├── ✨ static/            # style.css, main.js
└── 🖼️ assets/            # README images

## 📖 About

**Smart Waste Management System** is an IoT-enabled full-stack web dashboard modeled on the **Nagpur# Smart Waste Management Analytics Dashboard

A web-based Smart Waste Management Analytics Dashboard modeled on the Nagpur Municipal Corporation. It monitors **50 waste bins across 5 zones** with **3 user roles** (Admin, Supervisor, and Viewer), combines simulated IoT sensor data with interactive visualizations, and uses a **Random Forest** model to forecast 7-day bin fill levels.

## Tech Stack
- **Backend:** Python, Flask, SQLite
- **Frontend:** HTML, CSS, JavaScript, Chart.js, Leaflet
- **Machine Learning & Data:** Random Forest (7-day fill-level forecasting), Python IoT Sensor Simulator

## Features
- Role-based access (Admin, Supervisor, Viewer)
- Zone-wise and bin-wise waste level tracking across 5 zones and 50 bins
- Interactive charts and map view
- 7-day fill-level forecasting
- CSV data export

## How to Run Locally
1. Clone the repository:
   ```bash
   git clone [https://github.com/Snehal8208/smart-waste-management-dashboard.git](https://github.com/Snehal8208/smart-waste-management-dashboard.git)
   cd smart-waste-management-dashboard
<div align="center">


