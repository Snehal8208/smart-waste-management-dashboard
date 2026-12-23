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
