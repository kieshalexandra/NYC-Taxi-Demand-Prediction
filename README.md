# **NYC Taxi Demand and Earnings Prediction**

Name: Kiesha Lexandra Krisna

Student ID: 1316980

## **Research Goal**

The aim of this research is to analyze and model hourly taxi earnings across New York City by incorporating:
- Taxi trip data from the NYC TLC
- Points of Interest (POI) data
- Weather data from NCEI
- Flight activity at major NYC airports (JFK, LGA, EWR)
- Public Holiday Data

The models tested include Linear Regression and Gradient Boosted Regression Trees.

# **Timeline**
Data used is from October 2024 - May 2025.

# **Setup Instructions**
## Data Requirements
Before running any files, ensure you have downloaded the following datasets and saved them into ./data/raw/:
- TLC Trip Data (Oct 2024 – May 2025) -> [https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page](url)
- POI Data -> [https://data.cityofnewyork.us/City-Government/CommonPlace/rxuy-2muj](url)
- Flight Data -> [https://www.aspm.faa.gov/apm/sys/AnalysisAP.asp](url)
    - JFK, LGA, EWR only
    - Filtered to 2024-10-01 → 2025-05-31
    - Grouped by date using flight plan
- Taxi Zone Geometries
    - Shapefile: [https://d37ci6vzurychx.cloudfront.net/misc/taxi_zones.zip](url)
    - Lookup Table: [https://d37ci6vzurychx.cloudfront.net/misc/taxi_zone_lookup.csv](url)

## Environment Setup
Install dependencies using:
```
pip install -r requirements.txt
```

## Execution Workflow
**1. Preprocessing**
  - Run weather_preprocessing.ipynb
  - Run POI_preprocessing.ipynb
  - Run preprocessing.ipynb

**2. Exploratory Data Analysis**
  - Run EDA.ipynb to visualize taxi demand, earnings patterns, and correlations.

**3. Modeling**
  - Run Modelling.ipynb to train and evaluate:
      - Linear Regression (with log-transformed earnings)
      - Gradient Boosted Trees (GBT)

# Outputs
- Temporal and spatial visualizations of demand and earnings
- Borough-level and citywide model evaluation (RMSE, MAE, R²)
- Comparative analysis of LR vs GBT performance
- Spatial residual maps to identify model weaknesses
