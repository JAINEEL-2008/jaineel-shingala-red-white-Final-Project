# Air Quality Data Analysis & Visualization Project

A comprehensive **Air Quality Data Analysis and Visualization** project built in Python using **NumPy**, **Pandas**, **Matplotlib**, and **Seaborn**, encapsulated within an Object-Oriented (`AirQualityDataAnalyzer` / `AdvancedAirQualityAnalyzer`) architecture and packaged in a Jupyter Notebook (`air quality.ipynb`).

## Project Overview

This project analyzes the **`AirQualityUCI.xlsx`** dataset (sheet: `AirQualityUCI`, 9,357 rows × 15 columns) following the complete end-to-end data analysis specification—from exception-safe Excel/CSV loading and UCI-specific missing value handling to NumPy operations, advanced aggregations, multi-library visualizations, and an interactive menu-driven console interface.

## Key Features

### 1. Object-Oriented Programming (OOP)
* **`AirQualityDataAnalyzer` (Base Class):**
  * `__init__` constructor & `__del__` destructor.
  * Operator overloading: `__len__`, `__str__`, and `__add__` (combines two analyzers' datasets).
* **`AdvancedAirQualityAnalyzer` (Subclass):**
  * Demonstrates **inheritance**, `super()` calls, and **method overriding** (`explore_data()`).
  * Adds `executive_summary_report()` for high-level insights on peak pollution hours and seasons.

### 2. Data Loading, Exploration & UCI-Specific Cleaning
* **Safe Loading:** `load_data()` supports both `.xlsx`/`.xls` (via `openpyxl`) and `.csv` files with `try/except` error handling.
* **Exploration:** Uses `head()`, `info()`, `describe()`, `NaN` counts, and `-200` sentinel value detection.
* **Cleaning & Feature Extraction:**
  * Replaces UCI sentinel missing values (**`-200`**) with `NaN`.
  * Drops `NMHC(GT)` (>80% missing: 8,443 of 9,357 rows).
  * Combines `Date` and `Time` into `DateTime` and extracts `Year`, `Month`, `Day`, `Hour`, and `Season`.
  * Removes duplicate rows and imputes remaining missing numeric readings with the column **median**.

### 3. NumPy & Pandas Operations
* **NumPy Arrays:** Array creation, indexing, slicing with steps, and boolean filtering (`CO(GT) > 5.0`).
* **Feature Engineering:** Computes `CO_to_NOx_Ratio`, `Log_C6H6`, `Total_NOx_NO2`, and `Air_Quality_Level` (`Good`, `Moderate`, `Unhealthy`, `Severe`).
* **Combining & Splitting:** Demonstrates `merge`, `concat`, and `join`, plus splitting the dataset by `Season`.
* **Search, Sort & Filter:** Filters by `Season` and minimum `CO(GT)` threshold with custom sorting.
* **Aggregations & Statistics:** Computes `sum()`, `mean()`, `count()`, `std()`, `var()`, and `quantile([0.25, 0.50, 0.75, 0.90])`.
* **Advanced Operations:** Pivot tables with re-indexed/renamed labels and `groupby()` + `transform()` (`Monthly_Mean_CO`, `CO_Diff_From_Monthly_Mean`).

### 4. Visualizations & Reporting
Automatically generates and saves high-resolution PNG charts in `air_quality_outputs/`:
* **Matplotlib Dashboard (`air_quality_matplotlib_dashboard.png`):** 2×3 subplot grid featuring Bar, Line, Scatter, Pie, Histogram, and Stack Plot charts.
* **Seaborn Analysis (`air_quality_seaborn_analysis.png`):** Pollutant & Weather Correlation Heatmap and Box Plot (`CO(GT)` by Season).

### 5. Interactive Menu-Driven Console UI
Includes a `main_menu()` function (options `1–14` plus `0` to Exit) to run every analysis step interactively and export the cleaned dataset to CSV.

## Project Structure

```text
.
├── air quality.ipynb                     # Main Jupyter Notebook
├── AirQualityUCI.xlsx                    # Input dataset
├── README_AirQuality.md                  # Project documentation
└── air_quality_outputs/                  # Auto-generated on run
    ├── air_quality_cleaned.csv
    ├── air_quality_matplotlib_dashboard.png
    └── air_quality_seaborn_analysis.png
```

## Prerequisites & Setup

1. **Python 3.8+** installed.
2. Install the required libraries (including `openpyxl` for reading `.xlsx` files):
   ```bash
   pip install pandas numpy matplotlib seaborn openpyxl jupyter
   ```
3. Ensure `AirQualityUCI.xlsx` is placed in the **same directory** as `air quality.ipynb`.

## How to Run

1. Open Jupyter Notebook / JupyterLab / VS Code:
   ```bash
   jupyter notebook "air quality.ipynb"
   ```
2. Run the cells sequentially from top to bottom.
3. *(Optional)* To launch the interactive console menu, uncomment `# main_menu()` in **Section 5** and run that cell.

## Key Findings

* **Missing Data:** The raw dataset encodes missing values as `-200`, with `NMHC(GT)` missing over 80% of its readings.
* **Temporal Patterns:** Pollutant concentrations (`CO(GT)`, `C6H6(GT)`, `NOx(GT)`) fluctuate significantly across seasons and peak during daytime traffic hours.
* **Outputs:** All cleaned data and generated charts are saved automatically to the `air_quality_outputs/` folder for reporting.