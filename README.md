# 📊 AAL Q4 Sales Analysis (2020)

## 📌 Project Overview

This project analyzes **AAL’s Q4 2020 apparel sales data** across Australian states, demographic groups, and time-of-day segments.
The goal is to generate actionable insights for the **Sales & Marketing (S\&M) team**, enabling data-driven decisions on **expansion, promotions, and customer targeting**.

---

## 🛠️ Key Steps Performed

1. **Data Wrangling**

   * Checked for missing/incorrect values using `isna()` / `notna()`.
   * Cleaned categorical fields (e.g., `Time` column).
   * Normalized numerical columns (`Sales`, `Unit`) using MinMaxScaler.

2. **Descriptive Statistical Analysis**

   * Computed **mean, median, mode, standard deviation**.
   * Identified **highest & lowest performing groups**.

3. **Data Visualization**

   * **State-wise Sales by Group** (bar chart).
   * **Group-wise Sales Across States** (heatmap).
   * **Time-of-Day Analysis** (bar chart for Morning, Afternoon, Evening).
   * **Temporal Trends**: Daily, Weekly, Monthly, and Quarterly.

4. **Report Generation**

   * Integrated code, plots, and insights in a **Jupyter Notebook**.
   * Used **Markdown + Seaborn/Matplotlib** for a clean analytical report.
   * Final recommendations provided for S\&M strategy.

---


## 📊 Visuals in the Notebook

* **Box Plot** → Descriptive statistics for Units & Sales.
* **Distribution Plot** → Sales distribution with KDE.
* **Heatmap** → Group vs State sales comparison.
* **Bar Charts & Line Charts** → Temporal (daily, weekly, monthly, quarterly) trends.

---

## 🖥️ Tech Stack

* **Python 3.x**
* **Libraries**: Pandas, NumPy, SciPy, Matplotlib, Seaborn, Scikit-learn, JupyterLab

---

## 🚀 How to Run

1. Clone this repo:

   ```bash
   git clone git@github-personal:codewithvishrut/sales-analysis.git
   cd sales-analysis
   ```
2. Launch JupyterLab:

   ```bash
   jupyter lab
   ```
3. Open `Sales_Analysis.ipynb` and run cells.

---
