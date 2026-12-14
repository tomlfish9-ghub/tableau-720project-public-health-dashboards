# Public Health Data Visualization 720 Project – Tableau

## Project Overview

This project features three interactive Tableau dashboards developed as part of an academic project. The visualizations use publicly available health datasets from the Centers for Disease Control and Prevention (CDC) to explore trends and geographic differences in important public health indicators.

The project focuses on adult obesity and weight status, heart disease mortality, and diabetes prevalence. The original datasets were filtered to create smaller CSV extracts that retained the information relevant to the dashboards while meeting the academic assignment's file-size requirements.

The project demonstrates the use of Tableau to organize, analyze, and communicate population health information through interactive data visualizations.

---

## Dashboard 1: Adult Obesity and Weight Status

**Overview:** Examines adult obesity and weight status trends from 2019 through 2024 across selected Eastern Time Zone states.

**Visualization:** Line chart displaying changes over time and allowing comparisons between states.

**Interactive Features:**

- Location Description filter to select or deselect individual states.
- Class filter to focus on obesity and weight status.
- Tooltips displaying values for individual states and years.

**Data Source:** [CDC – Nutrition, Physical Activity, and Obesity](https://catalog.data.gov/dataset/nutrition-physical-activity-and-obesity-behavioral-risk-factor-surveillance-system-f39ce)

**Filtered Dataset:** `data/adult_obesity_brfss_extract.csv`

**Interactive Dashboard:** [View on Tableau Public](https://public.tableau.com/views/8_4FinalProject_Fisher_Tom/Adultobesityweightstatusestimates)

**Dashboard Preview:**
![Adult Obesity Dashboard](screenshots/adult-obesity.png)


---

## Dashboard 2: Heart Disease Mortality Among Adults Aged 35 and Older

**Overview:** Explores geographic differences in heart disease mortality rates across the United States. Mortality rates are measured per 100,000 population.

**Visualization:** Geographic map using color shading to represent differences in mortality rates.

**Interactive Features:**

- Sex filter to examine demographic differences.
- Race/Ethnicity filter to compare population groups.
- Geographic tooltips displaying mortality rates.

**Data Source:** [CDC – Heart Disease Mortality Data Among U.S. Adults (35+)](https://data.cdc.gov/Heart-Disease-Stroke-Prevention/Heart-Disease-Mortality-Data-Among-US-Adults-35-by/55yu-xksw/about_data)

**Filtered Dataset:** `data/heart_disease_mortality_extract.csv`

**Interactive Dashboard:** [View on Tableau Public](https://public.tableau.com/views/8_4FinalProject_Fisher_Tom/Adultsaged35mortalityrateper100000population)

**Dashboard Preview:**
![Heart Disease Mortality Dashboard](screenshots/heart-disease-mortality.png)


---

## Dashboard 3: Age-Adjusted Diabetes Prevalence

**Overview:** Compares age-adjusted diabetes prevalence across selected Eastern Time Zone states using the U.S. Chronic Disease Indicators dataset.

**Visualization:** Horizontal bar chart ranking states by reported diabetes prevalence.

**Interactive Features:**

- Topic filter to focus on diabetes.
- Data Value Type filter to examine age-adjusted prevalence.
- Tooltips displaying state-specific prevalence values.

**Data Source:** [CDC – U.S. Chronic Disease Indicators](https://data.cdc.gov/Chronic-Disease-Indicators/U-S-Chronic-Disease-Indicators/hksd-2xuw/about_data)

**Filtered Dataset:** `data/diabetes_chronic_disease_indicators_extract.csv`

**Interactive Dashboard:** [View on Tableau Public](https://public.tableau.com/views/8_4FinalProject_Fisher_Tom/Age-adjustedprevalence)

**Dashboard Preview:**
![Diabetes Prevalence Dashboard](screenshots/diabetes-prevalence.png)


---

## Data Preparation & Sources

The original CDC datasets were filtered to create smaller CSV extracts for the academic assignment. The extracts contain selected variables and records relevant to the three visualizations.

The original datasets, included CSV files, field descriptions, and data characteristics are documented in [DATA_SOURCES.md](DATA_SOURCES.md).

The CSV extracts are available in the [`data/`](data/) folder.

---

## Tools & Technologies

- Tableau Public
- Public health datasets from the CDC
- CSV data files
- Data visualization and interactive dashboard development

## Project Skills Demonstrated

- Public health data exploration
- Working with structured CSV datasets
- Data filtering and selection
- Population health data visualization
- Geographic and demographic comparisons
- Interactive dashboard development
- Communicating healthcare information through visual analytics

## Project Purpose

This project demonstrates the application of data visualization techniques to public health data, with an emphasis on communicating trends, geographic differences, and population health indicators through interactive dashboards.
