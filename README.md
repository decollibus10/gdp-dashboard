# 🌍 GDP Dashboard

**An interactive web dashboard for students, analysts, and anyone curious about economics, showing how the GDP (gross domestic product, the total value of goods and services a country produces) of different countries has changed over time.**

[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://gdp-dashboard-template.streamlit.app/)

## 💡 Why it matters

Comparing economies from a spreadsheet is hard. This dashboard turns GDP data into charts you can filter by country and year in your browser.

## ✅ What it does

- 📈 Charts GDP for selected countries from 1960 to 2022.
- 🌐 Lets you pick which countries to compare.
- 🗂️ Reads its data from a CSV file in `data/gdp_data.csv`.
- 🐍 Built with Streamlit, a Python library for turning scripts into web apps, and pandas for data handling.

This project started from Streamlit's GDP dashboard template.

## 🚀 How to run it on your own machine

1. Install the requirements

   ```
   $ pip install -r requirements.txt
   ```

2. Run the app

   ```
   $ streamlit run streamlit_app.py
   ```

## 🔧 For developers

- `streamlit_app.py`: the app.
- `data/gdp_data.csv`: the GDP data.
- `.devcontainer/`: a dev container setup.

Licensed under Apache 2.0 (see [LICENSE](LICENSE)).

---

🏷️ **Keywords:** GDP, economics, data visualization, dashboard, Streamlit, Python, pandas, data analysis, charts
