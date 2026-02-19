🏥 Predictive Waterborne Disease Outbreak Dashboard
Delhi Zone-Based 48-Hour Early Warning System

📌 Overview

The Predictive Waterborne Disease Outbreak Dashboard is a zone-based AI monitoring system designed to forecast potential disease outbreaks across Delhi 48 hours in advance using water quality surveillance data.

The system analyzes water parameters such as pH, turbidity, contamination indicators, and environmental factors to:

Predict expected cases in the next 48 hours

Calculate outbreak probability

Assign risk levels

Categorize Delhi zones into GREEN / ORANGE / RED

Provide an interactive command-center style dashboard

This project was built as part of a Round-2 Hackathon challenge with a focus on:

Larger dataset

Improved EDA

Zone-based categorisation

Professional full-stack architecture

🎯 Problem Statement

Waterborne diseases are strongly correlated with water contamination and environmental conditions.

Early detection of outbreak probability enables:

Faster public health intervention

Reduced hospital burden

Better resource allocation

Prevention of large-scale spread

This system provides a proactive AI-based early warning mechanism for decision-makers.

🧠 System Architecture

Frontend Dashboard
⬇
Flask Backend API
⬇
ML Model (model.py)
⬇
Delhi Water Dataset (delhi_water_data.xlsx)

📂 Project Structure

disease-outbreak-dashboard/
│
├── backend/
│ ├── app.py # Flask API server
│ ├── model.py # Prediction logic
│ ├── utils.py # Zone aggregation & risk logic
│ ├── data/
│ │ └── delhi_water_data.xlsx
│ └── requirements.txt
│
├── frontend/
│ ├── index.html # Dashboard layout
│ ├── style.css # UI styling
│ ├── script.js # API fetch + Charts + Map logic
│
└── README.md

🔍 Dataset

We use:

backend/data/delhi_water_data.xlsx

The dataset contains:

Date

Zone

Water quality parameters (pH, turbidity, dissolved oxygen, etc.)

Contamination indicators

The data is aggregated zone-wise before prediction.

🤖 Model Output

For each zone, the system predicts:

zone

predicted_cases_48h

outbreak_probability

risk_level

zone_category

Risk Classification Logic

LOW → probability < 0.30 → GREEN

MEDIUM → 0.30 to 0.60 → ORANGE

HIGH → > 0.60 → RED

🌐 API Endpoint

GET /predict-zones

Returns zone-wise outbreak predictions in JSON format.

📊 Dashboard Features
1️⃣ Global KPIs

Total Predicted Cases

Zones in High Risk

Average Outbreak Probability

Most Critical Zone

2️⃣ Zone Summary Cards

Predicted cases (48h)

Outbreak probability (%)

Risk badge

Color-coded category

3️⃣ Delhi Risk Map

Interactive Leaflet map

Pulsating high-risk zones

Color-coded visualization

4️⃣ Charts

Predicted Cases Comparison (Bar Chart)

Historical vs 48h Forecast (Line Chart)

Outbreak Probability Progress Indicators

5️⃣ Model Insights

Key analytical observations

Zone-level risk analysis

🛠 Tech Stack

Backend:

Python

Flask

Pandas

Scikit-learn

Frontend:

HTML

CSS

Vanilla JavaScript

Chart.js

Leaflet.js

🚀 How to Run

1️⃣ Install Dependencies

pip install -r backend/requirements.txt

2️⃣ Run Backend

cd backend
python app.py

3️⃣ Open Frontend

Open frontend/index.html in your browser.

📈 Future Improvements

Real-time IoT water sensor integration

Cloud deployment (AWS / Azure)

SMS alert system for authorities

Advanced time-series models (LSTM / Prophet)

Integration with hospital admission records

District-level micro prediction

🏆 Hackathon Value Proposition

Zone-based public health intelligence

48-hour early outbreak detection

Decision-support dashboard for authorities

Scalable and deployable architecture

Real-world implementation potential
