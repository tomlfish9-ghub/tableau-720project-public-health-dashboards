### Data Sources & Data Preparation ###

## Overview

The three Tableau dashboards in this project were developed using publicly available datasets published by the Centers for Disease Control and Prevention (CDC).

The original datasets were filtered to create smaller CSV extracts that retained the information relevant to the visualizations while meeting the file-size requirements of the academic assignment.

The CSV files included in this repository represent the selected data used for the Tableau dashboards. They are not complete copies of the original CDC datasets.

## 1. Adult Obesity and Weight Status

**Original Dataset:** Nutrition, Physical Activity, and Obesity – Behavioral Risk Factor Surveillance System (BRFSS)

**Publisher:** Centers for Disease Control and Prevention (CDC)

**Original Source:**  
https://catalog.data.gov/dataset/nutrition-physical-activity-and-obesity-behavioral-risk-factor-surveillance-system-f39ce

**Repository File:** `data/adult_obesity_brfss_extract.csv`

**Fields Included:**
- `YearStart`
- `LocationDesc`
- `Class`
- `Data_Value`

**Filtered CSV Characteristics:**
- Years represented: 2019–2024.
- Geographic selection: 17 states.
- Health categories: Fruits and Vegetables, Obesity / Weight Status, and Physical Activity.

**Dashboard Focus:** Adult obesity and weight status trends across selected Eastern Time Zone states.

## 2. Heart Disease Mortality

**Original Dataset:** Heart Disease Mortality Data Among U.S. Adults (35+) by State, Territory, and County

**Publisher:** Centers for Disease Control and Prevention (CDC)

**Original Source:**  
https://data.cdc.gov/Heart-Disease-Stroke-Prevention/Heart-Disease-Mortality-Data-Among-US-Adults-35-by/55yu-xksw/about_data

**Repository File:** `data/heart_disease_mortality_extract.csv`

**Fields Included:**
- `Year`
- `LocationDesc`
- `Cardiovascular Disease`
- `Data_Value (per 100,000 population)`
- `Sex`
- `Race/Ethnicity`

**Filtered CSV Characteristics:**
- Year represented: 2020.
- Geographic information: State, territory, and county-level records.
- Demographic categories: Sex and race/ethnicity.

**Dashboard Focus:** Geographic differences in heart disease mortality among adults aged 35 and older.

## 3. Age-Adjusted Diabetes Prevalence

**Original Dataset:** U.S. Chronic Disease Indicators

**Publisher:** Centers for Disease Control and Prevention (CDC)

**Original Source:**  
https://data.cdc.gov/Chronic-Disease-Indicators/U-S-Chronic-Disease-Indicators/hksd-2xuw/about_data

**Repository File:** `data/diabetes_chronic_disease_indicators_extract.csv`

**Fields Included:**
- `YearStart`
- `LocationDesc`
- `Topic`
- `DataValueType`
- `DataValue (%)`

**Filtered CSV Characteristics:**
- Years represented: 2019–2023.
- Geographic selection: 17 states.
- Topic: Diabetes.
- Data value types include crude prevalence, age-adjusted prevalence, number, age-adjusted rate, and crude rate.

**Dashboard Focus:** Comparison of age-adjusted diabetes prevalence across selected Eastern Time Zone states.

## Data Attribution

The original datasets are publicly available through CDC and Data.gov resources. The original sources are credited above.

The filtered CSV extracts are provided for transparency and to document the data used in the academic Tableau project. Refer to the original CDC datasets for the complete data and additional methodological information.
