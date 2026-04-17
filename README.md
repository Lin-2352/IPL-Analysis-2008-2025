# IPL Analysis 2008-2025 (Power BI Project)

## Overview
This repository contains a comprehensive Power BI dashboard and data analytics project exploring 18 seasons of the Indian Premier League (IPL) from 2008 to 2025. The goal of this project is to provide deep insights into team performance, historical stats, player metrics, and match outcomes through interactive data visualizations.

**Author:** Harsh Raj

## Features & Highlights
- **Interactive Dashboards:** Built using Power BI to filter and slice data across different seasons, teams, and venues.
- **Data Cleaning & Exploration:** Python (Pandas) and Jupyter Notebooks were used to process raw data and aggregate vital statistics.
- **Business Requirements:** The project includes a formal Business Requirements Document (BRD) outlining the analytical goals and KPIs.
- **Detailed Insights:** Covers Orange cap/Purple cap contenders, win-loss margins, toss impact, and ball-by-ball analysis.

## Project Structure
- `Project/`: Contains all Power BI report files (`.pbix`, `.pbip`, `.pbit`) and definitions, as well as the Semantic Model.
- `Project/IPL Analysis 2008 - 2025 Data/`:
  - **IPL Cleaned Data:** Ready-to-use CSV files `ball_by_ball_data.csv`, `ipl_matches_data.csv`, `players-data-updated.csv`, and `teams_data.csv`.
  - **IPL Raw Data:** Raw JSON and YAML sets sourced from Cricsheet.
  - **ipl-stats-breakdown-by-season.ipynb:** The Jupyter Notebook used for initial data cleaning and EDA.
- `IPL Analysis (2008-2025).pdf`: Generated static report of the dashboard.
- `IPL_Analysis(2008-2025)_Business_Requirements_Document_HarshRaj_2305130.pdf`: The BRD explaining project scoping.

## Data Sources
The dataset originates from [Cricsheet](https://cricsheet.org/) (providing structured ball-by-ball cricket data). 
The cleaned version of this historical data used in this project is maintained and downloaded from the Kaggle dataset: 
🔗 [IPL Dataset 2008 to 2025 by Abhishek Marathe](https://www.kaggle.com/datasets/maratheabhishek/ipl-dataset-2008-to-2025)

## Tech Stack
- **Power BI** (Data Modeling, DAX, Dashboarding)
- **Python / Pandas** (Data Processing)
- **Jupyter Notebook** (EDA)

## How To Use
1. **View the Dashboard:** Open `Project/IPL Analysis 2008-2025.pbix` in Power BI Desktop to interact with the dashboard directly.
2. **Read the Reports:** PDF versions are available in the root directory for a quick overview without needing Power BI.
3. **Explore the Data:** Review the structured data inside the `IPL Analysis 2008 - 2025 Data/IPL Cleaned Data/` directory, or delve into the preprocessing logic recorded in the Jupyter notebook.

