# UPI & Digital Payment Fraud Detection — Exploratory & Statistical Analysis

## Business Overview
An end-to-end exploratory, statistical, and behavioral risk modeling audit of **6,362,620 transactions** from the PaySim mobile payment dataset to isolate fraud vectors, validate behavioral anomalies with SciPy hypothesis testing, and prototype a real-time transaction risk engine.

🔗 **[Launch Live Interactive Fraud Risk Simulator](https://megha344.github.io/UPI-Payment-Fraud-EDA/)**

---

## Tech Stack
- **Language:** Python 3.11
- **Data Manipulation & Feature Engineering:** `pandas`, `NumPy`
- **Statistical Hypothesis Testing:** `SciPy` (Mann-Whitney U Test, Chi-Square Test of Independence)
- **Data Visualization:** `Matplotlib`, `Seaborn`
- **Interactive Frontend & Risk Engine:** HTML5, CSS3, JavaScript (`Chart.js`)

---

## Executive Visual Analysis
![Fraud Analysis Charts](fraud_analysis_charts.png)

---

## Key Analytical Findings
1. **100% Channel Concentration:** All **8,213 fraudulent transactions** (representing **12.06B** in total fraud volume) occur exclusively in **`CASH_OUT`** (4,116 cases) and **`TRANSFER`** (4,097 cases). Zero fraud occurs in `PAYMENT`, `CASH_IN`, or `DEBIT`.
2. **Account-Emptying Anomaly:** **97.55%** of fraudulent transactions completely drain the sender's account balance (`newbalanceOrig == 0`), compared to **42.72%** in legitimate high-risk channel transactions ($\chi^2 = 10,048.71, p < 0.0001$).
3. **Off-Peak Temporal Vulnerability:** Fraud rates spike dramatically during late-night/early-morning hours (**03:00–05:00**), exceeding **22.1%** of channel traffic during off-peak automated attack windows.
4. **Transaction Value Skew:** Fraudulent transactions carry a median value **2.58x higher** than legitimate transactions (Mann-Whitney U $p < 0.0001$).

---

## Repository Structure
- `upi_fraud_analysis.ipynb` — Complete Python EDA, feature engineering, SciPy hypothesis tests, and rule backtesting.
- `fraud_analysis_charts.png` — 4-panel executive summary visualization exported from the notebook.
- `index.html` — Self-contained interactive executive dashboard and real-time behavioral fraud scoring simulator.