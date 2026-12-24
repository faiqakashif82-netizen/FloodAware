# FloodAware 
**Pakistan Flood Risk Intelligence & Community Preparedness**

Cosmo Hacks 2026, College/University division

## Problem
Heavy rain and floods disrupt students and communities in Pakistan. Official flood reports are long and technical, so it is hard to know what to prepare for and when.

## What FloodAware Does
- Studies PMD flood reports from 2010 to 2025
- Analyses daily rainfall for 8 cities
- Shows a city-month heavy rain calendar
- Offers a City Preparedness Checker with historical heavy rain chance and preparedness tips

## Key Findings
- More seasonal rain did not always mean a higher river flood level (2025 vs 2024).
- Some NASA POWER extreme values failed a cross-check, so I switched to ERA5. Correlation with PMD anomalies: 0.80 (ERA5) vs 0.73 (NASA POWER).
- Sialkot (9.1) and Islamabad (6.6) had the most heavy rain days (25 mm or more) per year.
- Islamabad, Peshawar and Sialkot also have a February-March heavy rain season.
- Machine learning did not clearly beat a simple seasonal baseline.

## Notebooks
1. `01_Research_and_Data_Collection.ipynb`: data, validation and analysis
2. `02_Machine_Learning.ipynb`: models, evaluation, calendar and City Preparedness Checker

## How to Run
Open a notebook in Google Colab and select **Runtime > Run all**. Then choose a city and month in the checker at the end of notebook 02.

## Data Sources
- Pakistan Meteorological Department, Flood Forecasting Division annual flood reports
- ERA5 reanalysis (Copernicus) via Open-Meteo
- NASA POWER (reference only)

## Limitations
This project does not predict floods. Rainfall values are gridded estimates for 8 cities only. For warnings, follow official PMD and NDMA alerts.

## AI Use
I used AI assistant (Claude) to help summarise PMD reports.

## Author
**Faiqa Kashif** (solo), BS Computer Science student
