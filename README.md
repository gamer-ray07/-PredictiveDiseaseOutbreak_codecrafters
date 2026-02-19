🏥 Delhi Waterborne Outbreak Prediction System
🚨 AI-Powered 48-Hour Early Warning Dashboard
🌍 Overview

The Delhi Waterborne Outbreak Prediction System is a zone-based AI monitoring platform that predicts potential disease outbreaks 48 hours in advance using water quality surveillance data.

Built for a Round-2 Hackathon, this system combines:

📊 Advanced Data Analysis

🤖 Machine Learning Prediction

🗺 Zone-Based Risk Mapping

📈 Interactive Command-Center Dashboard

to provide a real-time public health intelligence system.

🎯 Why This Project Matters

Waterborne diseases are strongly influenced by:

Contaminated water supply

Seasonal rainfall fluctuations

Sudden changes in pH & turbidity

Early detection allows:

⚡ Faster intervention

🏥 Reduced hospital overload

📍 Targeted zone-based action

📢 Proactive outbreak prevention

This system transforms water monitoring into actionable outbreak intelligence.

🔥 Key Features
🔮 48-Hour Case Forecast

Predicts expected disease cases for each Delhi zone.

📊 Outbreak Probability Score

Calculates outbreak likelihood (0–100%).

🚦 Automated Risk Classification

🟢 GREEN → Low Risk

🟠 ORANGE → Medium Risk

🔴 RED → High Risk

🗺 Interactive Zone Map

Color-coded Delhi map with real-time risk visualization.

📈 AI Dashboard Analytics

Global KPIs

Zone comparison charts

Forecast trend visualization

Probability indicators

Frontend Dashboard
        ↓
Flask Backend API
        ↓
ML Prediction Engine (model.py)
        ↓
Delhi Water Dataset (delhi_water_data.xlsx)

📂 Project Structure
disease-outbreak-dashboard/
│
├── backend/
│   ├── app.py
│   ├── model.py
│   ├── utils.py
│   ├── data/
│   │   └── delhi_water_data.xlsx
│   └── requirements.txt
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   ├── script.js
│
└── README.md

📊 Prediction Output Format

Example API Response:

{
  "zone": "South Delhi",
  "predicted_cases_48h": 210,
  "outbreak_probability": 0.82,
  "risk_level": "HIGH",
  "zone_category": "RED"
}

🚦 Risk Logic
Probability	Risk Level	Zone
< 30%	LOW	🟢 GREEN
30–60%	MEDIUM	🟠 ORANGE
> 60%	HIGH	🔴 RED
🛠 Tech Stack
🖥 Backend

Python

Flask

Pandas

Scikit-learn

🎨 Frontend

HTML

CSS

Vanilla JavaScript

Chart.js

Leaflet.js

🚀 How To Run
1️⃣ Install Dependencies
pip install -r backend/requirements.txt

2️⃣ Start Backend
cd backend
python app.py

3️⃣ Open Dashboard

Open:

frontend/index.html


in your browser.

📈 Future Enhancements

Real-time IoT water sensor integration

Cloud deployment (AWS / Azure)

SMS alert system

LSTM / Prophet time-series models

Hospital data integration

🏆 Hackathon Impact

✔ AI-driven outbreak intelligence
✔ Zone-level public health monitoring
✔ 48-hour proactive detection
✔ Clean full-stack architecture
✔ Real-world deployment potential
