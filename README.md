# 📊 Market Analysis with Pandas, NumPy, Matplotlib, and FRED API

This project performs a **market and economic analysis** using Python libraries such as **Pandas, NumPy, Matplotlib, and Plotly** along with the **FRED API** (Federal Reserve Economic Data).  
It visualizes **S&P 500 trends, unemployment rates, and participation rates across U.S. states**.

---

## 🚀 Features
- Install and set up data science libraries (`pandas`, `numpy`, `matplotlib`, `plotly`, `fredapi`).
- Fetch **S&P 500 index** data using the FRED API and plot it.
- Retrieve **state-wise unemployment rates** and visualize them with:
  - Line charts (time series trends)
  - Bar charts (comparisons, e.g., May 2020 snapshot)
- Analyze **labor force participation rate per state** and compare it with unemployment.
- Generate **multi-subplots** for state-wise unemployment vs participation rates.
- Focus on **specific state analysis** (e.g., New York).

---

## 📂 Code Workflow
1. **Setup & Imports**
   - Install and import required Python libraries.
   - Set plot styles for consistent visuals.

2. **S&P 500 Index**
   - Fetch the S&P 500 historical data from FRED.
   - Plot the long-term trend.

3. **Unemployment Rate**
   - Retrieve state-wise unemployment rate (%).
   - Clean and structure the dataset.
   - Visualize unemployment trends over time.
   - Plot May 2020 unemployment rates (pandemic impact).

4. **Participation Rate**
   - Collect labor force participation rate per state.
   - Merge with unemployment data for comparison.
   - Plot **unemployment vs participation** on dual-axis charts (per state).

5. **State-Specific Analysis**
   - Example with **New York** (2020–2022).
   - Compare unemployment vs participation side by side.

---

## 📷 Outputs

### 1️⃣ S&P 500 Trend
![SP500 Plot](images/sp500.png)

### 2️⃣ State-wise Unemployment vs Participation (Example: New York)
![New York Plot](images/new-york-graph.png)

---

## ⚡ Requirements
- Python 3.8+
- Libraries:
  ```bash
  pip install pandas numpy matplotlib plotly fredapi

## 🔑 Notes
- You need a **FRED API Key** → [Get it here](https://fred.stlouisfed.org/docs/api/api_key.html)  
- Replace the placeholder in the code with your key:
  ```python
  fred_key = 'put_your_key'