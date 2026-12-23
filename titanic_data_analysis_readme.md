# Titanic Data Analysis & Visualization Project

A comprehensive **Data Analysis and Visualization** project built in Python using **NumPy**, **Pandas**, **Matplotlib**, and **Seaborn**, encapsulated within an Object-Oriented (`TitanicDataAnalyzer` / `AdvancedTitanicAnalyzer`) architecture and packaged in a Jupyter Notebook (`titanic.ipynb`).

---

## Project Overview

This project adapts the full `SalesDataAnalyzer` specification to analyze the classic **`Titanic-Dataset.csv`** (891 rows, 12 columns). It demonstrates end-to-end data analysis workflows—from exception-safe data loading and cleaning to NumPy operations, advanced aggregations, multi-library visualizations, and an interactive menu-driven console interface.

---

## Key Features

### 1. Object-Oriented Programming (OOP)
- **`TitanicDataAnalyzer` (Base Class)** (aliased as `SalesDataAnalyzer` for specification compatibility):
  - `__init__` constructor & `__del__` destructor.
  - Operator overloading: `__len__`, `__str__`, and `__add__` (merges two analyzers' datasets).
- **`AdvancedTitanicAnalyzer` (Subclass)**:
  - Demonstrates **inheritance**, `super()` calls, and **method overriding** (`explore_data()`).
  - Adds `survival_summary_report()` for executive insights.

### 2. Data Loading, Exploration & Cleaning
- **Safe Loading:** `load_data()` handles `FileNotFoundError`, `EmptyDataError`, and unexpected exceptions.
- **Exploration:** Uses `head()`, `info()`, `describe(include="all")`, and missing-value summaries.
- **Cleaning & Type Conversion:**
  - Imputes missing `Age` with the **median** and `Embarked` with the **mode**.
  - Fills missing `Cabin` with `"Unknown"` and extracts a `Deck` feature.
  - Removes duplicate rows and casts `Survived`, `Pclass`, `Sex`, and `Embarked` to appropriate types.

### 3. NumPy & Pandas Operations
- **NumPy Arrays:** Array creation, indexing, slicing with steps, and boolean filtering.
- **Feature Engineering:** Computes `FamilySize`, `IsAlone`, `FarePerPerson`, and `LogFare`.
- **Combining & Splitting:** Demonstrates `concat`, `merge`, and `join`, plus splitting by `Pclass` and `Sex`.
- **Search, Sort & Filter:** Keyword search on passenger names, filtering by age/class, and sorting.
- **Aggregations & Statistics:** Computes `sum()`, `mean()`, `count()`, `std()`, `var()`, and `quantile([0.25, 0.50, 0.75, 0.90])`.
- **Advanced Operations:** Pivot tables with renamed/re-indexed labels and `groupby()` + `transform()` (`ClassMeanFare`, `FareDiffFromClassMean`).

### 4. Visualizations & Reporting
Automatically generates and saves high-resolution PNG charts in `titanic_outputs/`:
- **Matplotlib Dashboard (`titanic_matplotlib_dashboard.png`):** 2×3 subplot grid featuring Bar, Line, Scatter, Pie, Histogram, and Stack Plot charts.
- **Seaborn Analysis (`titanic_seaborn_analysis.png`):** Correlation Heatmap and Box Plot (Age by Class & Survival).

### 5. Interactive Menu-Driven Console UI
Includes a `main_menu()` function (options `1–14` plus `0` to Exit) to run every analysis step interactively and export results to CSV.

---

## Project Structure

```text
.
├── titanic.ipynb                 # Main Jupyter Notebook
├── Titanic-Dataset.csv           # Input dataset
├── README.md                     # Project documentation
└── titanic_outputs/              # Auto-generated on run
    ├── titanic_cleaned.csv
    ├── titanic_matplotlib_dashboard.png
    └── titanic_seaborn_analysis.png
```

---

## Prerequisites & Setup

1. **Python 3.8+** installed.
2. Install the required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Ensure `Titanic-Dataset.csv` is placed in the **same directory** as `titanic.ipynb`.

---

## How to Run

1. Open Jupyter Notebook / JupyterLab / VS Code:
   ```bash
   jupyter notebook titanic.ipynb
   ```
2. Run the cells sequentially from top to bottom.
3. *(Optional)* To launch the interactive console menu, uncomment `# main_menu()` in **Section 5** and run that cell.

---

## Key Findings

- **Gender & Class:** Female passengers and 1st Class passengers had significantly higher survival rates than male and 3rd Class passengers.
- **Outputs:** All cleaned data and generated charts are saved automatically to the `titanic_outputs/` folder for reporting.