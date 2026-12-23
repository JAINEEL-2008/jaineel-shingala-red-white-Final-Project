# Tata Technologies (TATATECH) — Investor Presentation Data Analysis

A comprehensive **Financial & Strategic Data Analysis** project built in Python using **NumPy**, **Pandas**, **Matplotlib**, and **Seaborn**, encapsulated within an Object-Oriented (`TataTechAnalyzer` / `AdvancedTataTechAnalyzer`) architecture and packaged in a Jupyter Notebook (`stock.ipynb`).

## Project Overview

This project extracts, structures, analyzes, and visualizes the key numerical and strategic datasets disclosed in the **Tata Technologies Investor Presentation — June 2026** (`TTL-Investor-Presentation-Jun-2026.pdf`, **BSE: `544028` | NSE: `TATATECH`**). All datasets are embedded directly inside the notebook, so it runs out-of-the-box without requiring external CSV or Excel files.

## Datasets Extracted from the Presentation

| Dataset | Scope | Key Metrics |
| :--- | :--- | :--- |
| **Quarterly Services Performance** | Q1 FY25 – Q4 FY26 | Services Revenue (`$Mn`), Non-Auto %, Auto %, QoQ Growth % |
| **Global ER&D Market Forecasts** | 2022, 2024, 2030E | Global ER&D Spending (`$Tn`), Outsourcing (`$Bn`) |
| **Automotive Software & Electronics** | 2024 vs 2035E | Market size (`$320B` → `$1,200B`) |
| **India Addressable ER&D Scenarios** | 2024 vs 2030E | Disrupted (`$31–32B`), Baseline (`$38–39B`), Accelerated (`$46–47B`) |
| **Customer Experience (NPS)** | 2024 vs 2025 | Tata Technologies (`38` → `64`) vs Competition (`25` → `61`) |
| **Full Vehicle Program (FVP) Track Record** | Cumulative | `250+` vehicle programs (30 yrs), `37+` FVPs, `15+` BEVs, `12+` MCFs, `5+` NEVs |

## Key Features

### 1. Object-Oriented Programming (OOP)
* **`TataTechAnalyzer` (Base Class):**
  * `__init__` constructor & `__del__` destructor.
  * Operator overloading: `__len__` and `__str__`.
* **`AdvancedTataTechAnalyzer` (Subclass):**
  * Demonstrates **inheritance**, `super()` calls, and adds `executive_summary_report()` highlighting strategic milestones.

### 2. Data Analysis & Transformations
* **NumPy Operations:** Array conversion, FY25/FY26 slicing, `argmax()`/`argmin()`, and boolean filtering.
* **Mathematical Operations & Indexing:** Adds `FY` labels and `Rev_Index_Base100` normalized to Q1 FY25.
* **Split & Combine:** Splits data by Fiscal Year (`FY25` vs `FY26`) and recombines using `pd.concat()`.
* **Search, Sort & Filter:** Filters quarters by minimum Services Revenue (`$Mn`) and sorts results.
* **Aggregations & Statistics:** Fiscal-year aggregations (`sum`, `mean`), standard deviation (`std`), variance (`var`), and quantiles (`25%`, `50%`, `75%`).
* **Advanced Operations:** Pivot tables of FY averages and `groupby()` + `transform()` (`FY_Mean_Rev`, `Diff_From_FY_Mean`).

### 3. Visualizations & Reporting
Automatically generates and saves high-resolution PNG charts in `stock_outputs/`:
* **Matplotlib Dashboard (`tatatech_dashboard.png`):** 2×3 subplot grid featuring Quarterly Services Revenue (Line), Auto vs Non-Auto Revenue (Stack Plot), Non-Auto Share % (Bar), NPS Comparison (Grouped Bar), India ER&D 2030E Scenarios (Bar), and Q4 FY26 Revenue Mix (Pie).
* **Seaborn Analysis (`tatatech_seaborn_analysis.png`):** Quarterly Revenue Metrics Correlation Heatmap and Full Vehicle Program (FVP) Track Record Bar Chart.

### 4. Interactive Menu-Driven Console UI
Includes a `main_menu()` function (options `1–10` plus `0` to Exit) to run every analysis step interactively and export results to CSV.

## Project Structure

```text
.
├── stock.ipynb                           # Main Jupyter Notebook
├── TTL-Investor-Presentation-Jun-2026.pdf # Source presentation
├── tatatech_quarterly_metrics.csv        # Auto-generated base quarterly CSV
├── README_Stock.md                       # Project documentation
└── stock_outputs/                        # Auto-generated on run
    ├── tatatech_analyzed_metrics.csv
    ├── tatatech_dashboard.png
    └── tatatech_seaborn_analysis.png
```

## Prerequisites & Setup

1. **Python 3.8+** installed.
2. Install the required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

## How to Run

1. Open Jupyter Notebook / JupyterLab / VS Code:
   ```bash
   jupyter notebook stock.ipynb
   ```
2. Run the cells sequentially from top to bottom.
3. *(Optional)* To launch the interactive console menu, uncomment `# main_menu()` in **Section 5** and run that cell.

## Key Takeaways

* **Services Recovery:** Services revenue rebounded from a trough of **$112.5M (Q1 FY26)** to **$132.6M (Q4 FY26)**.
* **Diversification:** Non-Auto revenue share expanded steadily from **14.6% (Q1 FY25)** to **19.9% (Q4 FY26)**.
* **Structural Tailwinds:** Embedded revenue grew at **+60.8% CAGR (FY23–FY26)**, Aerospace grew **8× (FY22–FY26)**, ES-Tec acquisition (up to **€75M**, 300+ engineers), BMW TechWorks India JV (**2,000+** headcount), and a **~18.0% exit EBITDA margin target for Q4 FY27**.