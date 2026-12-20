# Swiggy Order Quality & Refund Analyzer

An end-to-end Python data analytics pipeline that analyzes food delivery order quality, late/damaged deliveries, and refund leakage across restaurants. Built with pre-merge aggregations, a custom object-oriented scoring engine (`RestaurantIssueScorer`), and interactive `ipywidgets` filtering for operations teams.

## Key Features
- **Pre-Merge Aggregations:** Prevents many-to-many join explosions and double-counting when combining order, item, and refund tables.
- **Restaurant Issue Scoring (`RestaurantIssueScorer`):** Custom Python class that ranks restaurants by weighted issue severity, refund volume, and order quality metrics.
- **Interactive Operations Filter:** `ipywidgets`-powered dashboard controls to slice defect rates and refund impact by restaurant, issue type, and date range directly inside the notebook.
- **Debug Fix Log:** Documented trace of edge cases, schema mismatches, and logic fixes caught during pipeline development.

## Tech Stack
- **Language:** Python 3.x
- **Data Manipulation:** Pandas, NumPy
- **Interactivity:** `ipywidgets`
- **Visualization:** Matplotlib / Seaborn

## Repository Structure
```text
swiggy-refund-analyzer/
├── data/                   # Raw and processed datasets (or sample data)
├── notebooks/              # Main analysis & interactive ipywidgets dashboard
├── src/                    # RestaurantIssueScorer class & helper modules
├── debug_fix_log.md        # Logged bugs, root causes, and fixes
└── README.md
