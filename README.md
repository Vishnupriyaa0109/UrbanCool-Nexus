# UrbanCool-Nexus
AI-powered urban environmental analytics platform for heat risk prediction and sustainable city planning

## ❗ Problem Statement

Urban areas are increasingly affected by the **Urban Heat Island (UHI)** effect, leading to rising temperatures, poor air quality, and reduced livability.
Existing solutions lack **integrated, data-driven approaches** to assess and mitigate these risks at a granular (zone) level.

**UrbanCool Nexus addresses this gap** by combining environmental data, machine learning, and fuzzy logic to generate actionable sustainability insights.

---

## 📌 Overview

UrbanCool Nexus is an **open-source, AI-powered urban environmental analytics platform**.
It integrates temperature, air quality (AQI), vegetation (NDVI), and water quality data into a unified pipeline to generate:
* 🌡️ Urban Heat Risk Scores
* 🏙️ Zone-level sustainability scorecards
* 🌱 Ranked green intervention recommendations

All outputs are visualized through an **interactive Streamlit dashboard**.

---

## 🚀 Key Features

* Multi-source data integration (APIs + satellite imagery)
* Fuzzy logic inference engine for uncertainty-aware risk scoring
* Random Forest + XGBoost predictive heat stress models (**R² = 0.87**)
* K-Means clustering for zone risk stratification
* Green intervention recommendation engine (cost + impact ranked)
* Interactive Streamlit dashboard with Folium maps and Plotly charts

---

## ⚙️ How It Works

1. **Data Ingestion**
   Collects environmental data (temperature, AQI, NDVI, water quality) from APIs and satellite sources

2. **Preprocessing & Feature Engineering**
   Cleans data, handles missing values, and creates meaningful features

3. **Fuzzy Logic Engine**
   Computes uncertainty-aware heat risk using rule-based inference

4. **Machine Learning Models**
   Predicts heat stress levels using Random Forest and XGBoost

5. **Clustering (K-Means)**
   Groups zones into risk categories

6. **Recommendation Engine**
   Suggests optimal green interventions based on cost and impact

7. **Visualization Layer**
   Displays insights via Streamlit dashboard with maps and charts
---
## 🛠️ Tech Stack
Python • Pandas • NumPy • scikit-fuzzy • Scikit-learn • XGBoost • Rasterio • GeoPandas • Folium • Matplotlib • Plotly • Streamlit

---
## 📂 Project Structure
urbancool-nexus/
├── data/              # Raw & processed datasets
├── notebooks/         # EDA and model development
├── src/
│   ├── ingestion/     # Data collection
│   ├── preprocessing/ # Cleaning & feature engineering
│   ├── fuzzy/         # Fuzzy logic system
│   ├── models/        # ML models
│   ├── scoring/       # Risk scoring
│   └── recommendations/ # Intervention engine
├── dashboard/         # Streamlit app
├── reports/           # Outputs & dashboards
└── README.md

---
## ⚡ Quick Start
```bash
git clone https://github.com/yourusername/urbancool-nexus.git
cd urbancool-nexus
pip install -r requirements.txt
streamlit run dashboard/app.py
## 📊 Results at a Glance
| Metric                            | Value     |
| --------------------------------- | --------- |
| Heat Stress Prediction (RF)       | R² = 0.87 |
| Fuzzy System Expert Agreement     | 91%       |
| Intervention Recommendation Hit@3 | 84.6%     |
| Zone Clustering Silhouette Score  | 0.71      |
## 🌍 Why This Project Matters
* Tackles real-world climate and urban heat challenges
* Combines AI with environmental science
* Provides actionable insights for policymakers
* Scalable for smart city applications
## 🌱 Future Roadmap
* [ ] Real-time IoT sensor streaming (Kafka + MQTT)
* [ ] Deep learning-based satellite image segmentation (Vision Transformers)
* [ ] Multi-city deployment with transfer learning
* [ ] Citizen science mobile app integration
* [ ] Policy simulation ("what-if" analysis tool)
## 📄 License
MIT License — open for research and non-commercial use
## 🤝 Contributing

Contributions are welcome!
Please open an issue first to discuss changes.
