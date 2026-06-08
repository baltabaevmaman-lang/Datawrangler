# DataWrangler
**Module:** Data Wrangling and Visualization” 5COSC038C  
**Student ID:** 00021969  
**Academic Year:** 2025-2026 (Referral)

---

## Overview

DataWrangler is an interactive web application built with Streamlit that acts as a complete data preparation studio. Users can upload any CSV, Excel, or JSON dataset, profile and clean it interactively, explore it through visualizations, and export a cleaned version together with a full transformation report.

---

## Features

### Page A ” Upload & Overview
- Upload CSV, Excel (.xlsx / .xls), or JSON files
- Instant dataset profiling: shape, data types, missing values, duplicates, memory usage
- Column-by-column breakdown: type, missing count/percentage, unique count, sample value
- Missing values bar chart (colour-coded by severity)
- Summary statistics for numeric and categorical columns separately
- Raw data preview (first 100 rows)
- Reset session button to clear all data

### Page B ” Cleaning Studio
- **4.1 Missing Value Handling**  drop rows or columns, fill with constant / mean / median / mode / forward-fill / backward-fill
- **4.2 Duplicate Detection**  full-row or subset-based duplicate detection, keep first or last copy
- **4.3 Data Type Conversion**  convert columns to numeric (handles currency symbols), categorical, datetime, or string
- **4.4 Categorical Tools**  trim whitespace, change case, value mapping via JSON, group rare categories into "Other", one-hot encoding
- **4.5 Outlier Cleaning**  IQR and Z-score detection, winsorize (cap) or remove outlier rows
- **4.6 Normalization & Scaling**  Min-Max (0-1) and Z-score standardization
- **4.7 Column Operations**  rename, drop, create new column via formula, bin numeric column (equal-width or quantile)
- **4.8 Data Validation**  numeric range checks, allowed category checks, non-null constraint checks with exportable violation tables
- **Undo last step** and **Reset all transforms** available in the sidebar at all times

### Page C ” Visualization Builder
- 6 chart types: Histogram, Box Plot, Scatter Plot, Line Chart, Bar Chart, Heatmap / Correlation Matrix
- Dynamic axis selection (X, Y, colour/group-by)
- Aggregation options for bar charts: count, sum, mean, median
- Top-N category filtering for bar charts
- Numeric and categorical data filters
- Summary statistics shown below each chart
- All charts rendered with Plotly (interactive: zoom, pan, hover, export as PNG)

### Page D ” Export & Report
- Download cleaned data as CSV
- Download cleaned data as Excel (.xlsx)
- Download full transformation report as JSON (operation, parameters, affected columns, timestamp for every step)
- Download Python replay script (skeleton showing every step taken)
- Full transformation log table in the UI

---

## Project Structure

```
App.py                  # Main application (write to app.py in Colab, then run)
requirements.txt        # Python dependencies
README.md               # This file
AI_USAGE.md             # AI usage documentation
sample_data/
employee_data.csv   # Sample HR dataset (1 230 rows, 13 columns)
sales_data.csv      # Sample sales dataset (1 500 rows, 12 columns)
```

---

## Running Locally

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Copy App.py content into app.py, then run
streamlit run app.py
```

---

## Running in Google Colab

**Cell 1 ” Install dependencies:**
```python
!pip install -q streamlit openpyxl plotly
```

**Cell 2 ” Run the app:**
```python
exec(open("App.py").read())
```

After roughly 10 seconds a public URL will appear in the output:
```
=======================================================
  DataWrangler Pro is LIVE at:
  https://xxxxxxxx.lhr.life
=======================================================
```
Click the link to open the app. The tunnel (localhost.run ” no account or token required) stays active as long as the Colab cell is running.

---

## Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| streamlit | 1.32.0 | Web app framework |
| pandas | 2.0.0 | Data manipulation |
| numpy | 1.24.0 | Numerical operations |
| plotly | 5.18.0 | Interactive charts |
| openpyxl | 3.1.0 | Excel read/write |
| xlrd | 2.0.1 | Legacy .xls read support |

---

## Sample Datasets

| File | Rows | Columns | Description |
|------|------|---------|-------------|
| `employee_data.csv` | 1 230 | 13 | HR records with mixed types, nulls, duplicates, and outliers |
| `sales_data.csv` | 1 500 | 12 | Sales orders with inconsistent categories and missing values |

---

## AI Usage

See `AI_USAGE.md` for a full breakdown of what was assisted by AI and what was manually written and verified.
