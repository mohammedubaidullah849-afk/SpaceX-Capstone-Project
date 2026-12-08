# SpaceX Falcon 9 First-Stage Landing Prediction (IBM Applied Data Science Capstone)

**Author:** Mohammed Ubaidullah  
**GitHub Repository:** https://github.com/mohammedubaidullah849-afk/SpaceX-Capstone-Project

## Project Overview
This project predicts whether the SpaceX Falcon 9 first-stage booster will land successfully, enabling accurate launch cost estimation ($62M for reused boosters vs. $165M for expendable launches).

## Methodology & Key Findings
1. **Data Collection (SpaceX API & Web Scraping):** Collected 90 Falcon 9 launch records via SpaceX REST API v4 and scraped historical Falcon 9 launch tables from Wikipedia using BeautifulSoup.
2. **Data Wrangling:** Standardized landing outcomes (`True ASDS`, `True RTLS`, `True Ocean` -> `Class = 1` [66.7%]; failures/none -> `Class = 0` [33.3%]).
3. **Exploratory Data Analysis (Visualization & SQL):** Analyzed flight numbers, payload mass, orbit types, and yearly trends with Seaborn/Matplotlib and executed 10 analytical SQL queries.
4. **Interactive Visual Analytics:** Built geospatial launch site proximity maps with Folium and an interactive Plotly Dash dashboard (`spacex_dash_app.py`).
5. **Predictive Analysis (Classification):** Tuned Logistic Regression, SVM (`sigmoid` kernel), Decision Tree, and KNN via `GridSearchCV` (10-fold CV), achieving **83.33% test accuracy**.
