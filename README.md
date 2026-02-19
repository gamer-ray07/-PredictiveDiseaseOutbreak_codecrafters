🏥 Delhi Waterborne Outbreak Prediction System
🚨 AI-Based 48-Hour Early Warning Dashboard
🌍 Overview

An AI-powered zone-based monitoring system that predicts potential disease outbreaks 48 hours in advance using Delhi water quality surveillance data.

The system transforms environmental signals into actionable public health intelligence.

🔥 Key Capabilities

📊 Zone Comparison Charts

📈 Forecast Trend Visualization

🎯 Outbreak Probability Indicators

🚦 Automated Risk Classification

🗺 Interactive Delhi Risk Map

🧠 System Flow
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

🚦 Risk Classification Logic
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

🚀 How to Run

Install dependencies:

pip install -r backend/requirements.txt


Run backend:

cd backend
python app.py


Open frontend:

frontend/index.html


Now this will:

Render clean code blocks

Properly align folder structure

Show tables correctly

Improve readability

Look professional on GitHub
