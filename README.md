🏥 Delhi Waterborne Outbreak Prediction System
🚨 48-Hour Early Warning AI Dashboard
🌍 Overview

The Delhi Waterborne Outbreak Prediction System is a zone-based AI-powered monitoring dashboard that predicts potential disease outbreaks 48 hours in advance using water quality surveillance data.

Built for a Round-2 Hackathon, this system combines:

📊 Data Analysis

🤖 Machine Learning

🗺 Zone-Based Risk Mapping

📈 Interactive Dashboard Visualization

to provide a real-time decision-support system for public health authorities.

🎯 Why This Matters

Waterborne diseases are strongly linked to:

Contaminated water supply

Seasonal rainfall patterns

Changes in pH & turbidity levels

By detecting early signals in water quality data, this system helps:

⚡ Prevent large-scale outbreaks

🏥 Reduce hospital burden

📍 Identify high-risk zones early

📢 Enable proactive intervention

🧠 Core Features
🔮 48-Hour Prediction

Predicts expected disease cases 48 hours ahead for each Delhi zone.

📊 Outbreak Probability

Calculates the probability of outbreak (0–100%).

🚦 Risk Classification

Automatically assigns:

🟢 GREEN (Low Risk)

🟠 ORANGE (Medium Risk)

🔴 RED (High Risk)

🗺 Zone-Based Mapping

Interactive Delhi map with real-time risk visualization.

📈 Visual Analytics Dashboard

Global KPIs

Zone comparison charts

Probability progress indicators

Historical vs Forecast trends

🏗 System Architecture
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
│   ├── app.py              # Flask API
│   ├── model.py            # Prediction logic
│   ├── utils.py            # Zone & risk processing
│   ├── data/
│   │   └── delhi_water_data.xlsx
│   └── requirements.txt
│
├── frontend/
│   ├── index.html          # Dashboard UI
│   ├── style.css           # Modern styling
│   ├── script.js           # Charts + Map logic
│
└── README.md

📊 Model Output Format

Each zone returns:

{
  "zone": "South Delhi",
  "predicted_cases_48h": 210,
  "outbreak_probability": 0.82,
  "risk_level": "HIGH",
  "zone_category": "RED"
}

Risk Logic
Probability	Risk Level	Zone Category
< 30%	LOW	🟢 GREEN
30–60%	MEDIUM	🟠 ORANGE
> 60%	HIGH	🔴 RED
🛠 Tech Stack
Backend

Python

Flask

Pandas

Scikit-learn

Frontend

HTML

CSS

Vanilla JavaScript

Chart.js

Leaflet.js

🚀 Running the Project
Install Dependencies
pip install -r backend/requirements.txt

Start Backend
cd backend
python app.py

Open Dashboard

Open:

frontend/index.html

📈 Future Enhancements

Real-time IoT sensor integration

Cloud deployment

SMS alert system for authorities

Advanced time-series models (LSTM / Prophet)

Integration with hospital admission data
