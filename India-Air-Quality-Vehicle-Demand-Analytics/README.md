India Air Quality, Vehicle Demand & EV Transition Analytics
📌 Project Overview

This project presents an end-to-end data analytics study of air quality (AQI) in India and its relationship with vehicle demand, fuel mix (fossil vs electric), population exposure, and public health outcomes.

Using Python for data processing and Power BI for visualization, the project identifies high-risk states, policy intervention priorities, and market opportunities for electric vehicles and clean mobility.

🎯 Objectives

Analyze long-term air quality trends (AQI) across Indian states

Study the impact of vehicle growth and fossil fuel dependence on air pollution

Evaluate EV adoption readiness at a state level

Link air pollution with public health outcomes

Identify policy priority states using a composite risk index

📊 Data Sources

Air Quality Index (AQI): Day-wise, state-wise data for major Indian cities

Vehicle Registration Data: State-wise vehicle class and fuel type

Public Health Data: Disease outbreaks related to respiratory illnesses

Population Projections: State-year population estimates

(All datasets are sourced from publicly available Government of India portals.)

🛠 Tools & Technologies

Python: Pandas, NumPy, Matplotlib

Visualization: Power BI

Data Analysis: Correlation analysis, feature engineering

Version Control: GitHub

🧠 Methodology
1. Data Cleaning & Preparation

Converted date columns to datetime format

Handled missing values using median and logical imputation

Removed irrelevant columns and standardized categories

2. Feature Engineering

Average AQI per state and year

Vehicle demand per capita

Fossil vs electric fuel share

Pollution exposure index

Clean transition readiness score

3. Data Integration

Merged AQI, vehicle, population, and health datasets at state–year level

Created a master analytical table for modeling and visualization

4. Risk & Policy Analysis

Built a Policy Opportunity Index combining:

Air quality severity

Vehicle density

Pollution exposure

EV adoption gap

Classified states into:

High Risk – Immediate Intervention

Medium Risk – Transition Zone

Low Risk – Sustaining & Scaling

📈 Key Insights

High-risk states consistently show AQI > 200 with very low EV penetration

Fossil fuel vehicles dominate the market across all states

States with high vehicle demand but low EV share represent the largest market opportunity

Strong correlation observed between AQI, vehicle demand, and pollution exposure

EV adoption shows potential to improve AQI over a 3–5 year horizon

📊 Dashboard Preview

Screenshots of the Power BI dashboard are available below:






📁 Project Structure
India-Air-Quality-Vehicle-Demand-Analytics/
├── notebooks/
│   ├── 01_aqi_data_cleaning.ipynb
├── data/
│   └── processed/
│       ├── master_state_year.csv
│       ├── aqi_health.csv
│       └── aqi_vehicle.csv
├── dashboards/
│   └── air_quality_dashboard.pbix
└── README.md
📌 Outcomes & Use Cases

Policy planning for air quality and EV incentives

Market analysis for EV manufacturers and infrastructure providers

Public health risk assessment using environmental indicators

Portfolio project demonstrating data analytics, storytelling, and domain insight

🚀 Future Enhancements

City-level AQI modeling

Time-series forecasting of air quality

Machine learning models for AQI prediction

Deeper causal analysis between EV adoption and AQI improvement

👤 Author

Vamshi Kondra
Data Analytics | Python | Power BI | Policy & Market Insights

📎 This project is part of my data analytics portfolio.

