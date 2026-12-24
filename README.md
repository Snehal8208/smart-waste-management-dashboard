# Smart Waste Management Analytics Dashboard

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

<!-- Header Banner (Uses Capsule Render for an instant dynamic SVG banner—no image upload needed!) -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:006a4e,100:00b894&height=200&section=header&text=Smart%20Waste%20Management&fontSize=44&fontColor=ffffff&fontAlignY=38&desc=IoT%20Bin%20Monitoring%20%E2%80%A2%20Live%20Alerts%20%E2%80%A2%207-Day%20ML%20Forecasting&descAlignY=62&descSize=17" width="100%" />

<!-- Animated Typing Subtitle -->
<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=600&size=20&pause=1000&color=00B894&center=true&vCenter=true&width=650&lines=Real-Time+IoT+Waste+Analytics+Dashboard;Modeled+on+Nagpur+Municipal+Corporation+(NMC);5+Zones+%E2%80%A2+50+Smart+Bins+%E2%80%A2+Random+Forest+ML" alt="Typing SVG" />

<br/>

<!-- Tech Stack Badges -->
<p>
  <img src="https://img.shields.io/badge/PYTHON-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white" />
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

<!-- Quick Navigation Links -->
<p>
  <a href="#-about">📖 About</a> •
  <a href="#-key-features">✨ Features</a> •
  <a href="#-system-architecture">🏗️ Architecture</a> •
  <a href="#-ml-forecasting">🤖 ML</a> •
  <a href="#-quick-start">🚀 Quick Start</a> •
  <a href="#-api-endpoints">🔌 API</a>
</p>

</div>

---

## 📖 About

**Smart Waste Management System** is a full-stack web analytics dashboard modeled on the **Nagpur Municipal Corporation (NMC)**. It monitors **50 simulated IoT waste bins across 5 zones** in real time, provides role-based dashboards (**Admin, Supervisor, and Viewer**), visualizes live bin locations on an interactive map, and uses a **Random Forest** model to forecast 7-day fill levels so municipal teams can optimize collection routes before bins overflow.

---

## ✨ Key Features

| Feature | Description |
| :--- | :--- |
| 📡 **IoT Sensor Simulation** | Generates live bin fill-level updates across 5 zones and 50 waste bins (`simulator.py`). |
| 🗺️ **Interactive Map View** | Color-coded bin locations using **Leaflet.js** to spot critical bins at a glance. |
| 📊 **Real-Time Analytics** | Dynamic zone-wise charts and trends powered by **Chart.js**. |
| 🤖 **7-Day ML Forecasting** | Predicts future bin fill levels using **Random Forest** (`ml_model.py`). |
| 🔐 **Role-Based Access Control** | Secure login with tailored views for **Admin**, **Supervisor**, and **Viewer**. |
| 📥 **One-Click CSV Export** | Download structured bin data and reports for offline Excel/SQL analysis. |

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    A[IoT Bin Simulator<br/>simulator.py] --> B[(SQLite Database<br/>waste_mgmt.db)]
    B --> C[Flask Backend<br/>app.py]
    B --> D[Random Forest ML<br/>ml_model.py]
    D --> C
    C --> E[Interactive Dashboard<br/>Chart.js + Leaflet.js]
