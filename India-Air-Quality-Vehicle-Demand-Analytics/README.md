🚦 Data Analytics | Air Quality | EV Transition | Policy Insights

# 🇮🇳 India Air Quality, Vehicle Demand & Policy Analysis

## 📌 Project Overview
This project presents an **end-to-end data analytics study** of **air quality (AQI)** in India and its relationship with **vehicle demand, fuel mix (fossil vs electric), population exposure, and public health outcomes**.

Using **Python** for data analysis and **Power BI** for visualization, the project identifies **high-risk states**, **policy intervention priorities**, and **market opportunities** for electric vehicles (EVs) and clean mobility solutions.

---

## 🎯 Objectives
- Analyze long-term **Air Quality Index (AQI)** trends across Indian states  
- Study the impact of **vehicle growth and fossil fuel dependence** on air pollution  
- Evaluate **EV adoption readiness** across states  
- Link **air pollution with public health outcomes**  
- Identify **policy priority states** using a composite risk framework  

---

## 📊 Data Sources
- **Air Quality Index (AQI)**: Day-wise, state-wise AQI data for major Indian cities  
- **Vehicle Registration Data**: State-wise vehicle class and fuel-type registrations  
- **Public Health Data**: Disease outbreak data related to respiratory illnesses  
- **Population Projections**: State-level population estimates  

(All datasets are sourced from publicly available Government of India portals.)

---

## 🛠 Tools & Technologies
- **Python**: Pandas, NumPy, Matplotlib  
- **Data Analysis**: Feature engineering, correlation analysis  
- **Visualization**: Power BI  
- **Version Control**: GitHub  

---

## 🧠 Methodology
### 1. Data Cleaning & Preparation
- Converted date columns to datetime format  
- Handled missing values using median and logical imputation  
- Standardized categorical variables  

### 2. Feature Engineering
- Average AQI per state and year  
- Vehicle demand and fuel share (fossil vs electric)  
- Pollution exposure index  
- Clean transition readiness score  

### 3. Data Integration
- Merged AQI, vehicle, population, and health datasets at **state–year level**  
- Created a **master analytical dataset** for modeling and visualization  

### 4. Risk & Policy Analysis
- Developed a **Policy Opportunity Index** combining:
  - Air quality severity  
  - Vehicle demand pressure  
  - Pollution exposure  
  - EV adoption gap  
- Classified states into:
  - **High Risk – Immediate Intervention**
  - **Medium Risk – Transition Zone**
  - **Low Risk – Sustaining & Scaling**

---

## 📈 Key Insights
- Fossil fuel vehicles dominate the market across all states  
- States with high vehicle demand but low EV share represent the largest market opportunity  
- Strong correlation observed between **AQI, vehicle demand, and pollution exposure**  
- EV adoption shows potential to improve AQI over a **3–5 year horizon**  

---

## 📊 Dashboard Overview
The Power BI dashboard highlights:

- AQI trends by state (2015–2025)  
- Vehicle demand vs EV adoption across risk categories  
- Policy readiness and intervention prioritization  

### Dashboard Screenshots
![AQI Overview](dashboards/AQI Overview 1.png)
![Demand & EV Transition](dashboards/Demand and EV Transition 2.png)
![Market Prioritization](dashboards/Market Prioritization.png)

---

## 📁 Project Structure
```text
India-Air-Quality-Vehicle-Demand-Analytics/
├── notebooks/
│   └── 01_aqi_data_cleaning.ipynb
├── data/
│   └── processed/
│       ├── master_state_year.csv
│       ├── aqi_health.csv
│       └── aqi_vehicle.csv
├── dashboards/
│   ├── AQI_Overview.png
│   ├── Demand_EV_Transition.png
│   └── Market_Prioritization.png
└── README.md


