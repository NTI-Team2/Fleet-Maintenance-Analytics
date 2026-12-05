# Fleet Maintenance Analytics

**Maintenance Costs & High-Cost Repair Patterns** — Team 2, Fleet Analytics Challenge.

## Business question

> Where is the company spending the most on maintenance, and which repair cases deserve closer attention?

## What this project delivers

- A cleaned repairs dataset (`Data Processed/repairs_clean.csv`)
- An exploratory analysis of maintenance spending (`Notebooks/EDA.ipynb`)
- A classifier that labels each repair as **high-cost** or **lower-cost** (`Notebooks/Model.ipynb`)
- A Power BI dashboard (`Dashboard/`)

## Data

- **Source:** `Dataset/maintenancepo-truck.xlsx` (sheet `repairs`).
- **Size:** 1,854 raw rows, 1,851 after cleaning. Period: 2024-05-01 to 2025-05-05 (the first and last months are partial).
- **Fleet:** 208 trucks, 5 makes (Freightliner, Peterbilt, Kenworth, Volvo, International).
- The other files in `Dataset/` belong to the wider challenge and are not used in this analysis so far.

## Notebooks (run in this order)

| Notebook | Purpose |
|---|---|
| `Preprocessing.ipynb` | Cleans the raw repairs, builds features and the target, saves `Data Processed/repairs_clean.csv` |
| `EDA.ipynb` | Spending by category, truck, make and month; outliers; relationship between features and cost |
| `Model.ipynb` | Trains and compares classifiers, evaluates the chosen model |

The notebooks use relative paths, so they should be run from the `Notebooks/` folder. Read the cleaned file with `pd.read_csv(path, dtype={"truck_number": str})` to keep the leading zeros of truck numbers. Python packages are listed in `requirements.txt`.

## Preprocessing in short

- Removed 1 exact duplicate and 2 near-duplicates (same truck, date, amount and text; only a trailing newline or comma differed).
- Filled 6 missing `driver_name` values with "Unknown".
- Created `truck_number` from `unit_id` (4 digits). No truck has more than one `unit_id` spelling.
- Cleaned the description text (lowercase, typo fixes, line breaks replaced by " | ") into `description_clean`.
- **Categories:** 585 repairs were "Uncategorized". They were re-categorized with keyword rules (first match wins) into `repair_category` (19 categories, `Air Line` merged into `Air System`). `category_from_rules` marks these rows. Existing categories were not changed.
- **Date features:** `month`, `year_month`.
- **Text features:** `desc_length`, `word_count`, `job_types_count` (number of distinct categories found in the description).
- **Outliers:** IQR rule, upper bound 1,835.51$ → 135 repairs (7.3% of rows, 39.9% of spend). Flagged in `is_outlier`, not removed.
- **Review flag:** 23 repairs where the amount looks high for the description are flagged in `needs_review` with a reason in `review_reason` (a manual judgment, not proof of an error).
- **Target:** `high_cost` = 1 when `amount` is above the 75th percentile (809.50$) → 463 repairs (25%). p75 was chosen after comparing p50 to p95: it keeps the classes reasonably balanced, leaves enough positive cases for time-based validation, and covers about 68% of total spend.
- **Leakage:** `company_covered` = `amount` − `deduction_amount` in every row, so `company_covered` and `deduction_amount` are kept for reporting but **excluded from model features**.

## Main findings (EDA)

- Spending is concentrated: **Tires (21.8%), PM (16.4%) and Engine & Transmission (14.6%)** make up about 53% of the total.
- The 135 outliers explain almost 40% of the spend. In Engine & Transmission and Radiator, about 76% and 80% of the category spend comes from outliers.
- Longer and more varied invoices cost more (Spearman 0.35–0.39 with `word_count`, `desc_length`, `job_types_count`). Mileage is a weak signal (0.08) and month shows no relationship.
- Deductions total 56.5K$ (4.2% of spend) over 139 repairs.

## Model

- **Task:** classify a repair as high-cost or lower-cost.
- **Split:** time-based 60 / 20 / 20 (train 1,110, validation 370, test 371). The threshold (769.23$) is computed from the training set only.
- **Features:** `repair_category`, `make`, `odometer`, `word_count`, `job_types_count`, `month` (cyclic encoding).
- **Models compared** (time-series cross-validation, `class_weight="balanced"`): Logistic Regression, Decision Tree, Random Forest.

| Model | CV F1 | Validation F1 | Validation ROC AUC |
|---|---|---|---|
| Logistic Regression | 0.464 | 0.674 | 0.874 |
| Random Forest | 0.551 | 0.657 | 0.862 |
| Decision Tree | 0.493 | 0.567 | 0.820 |

**Chosen model:** Logistic Regression (best validation F1 and AUC, easy to explain).

**Test result:** ROC AUC 0.805, accuracy 0.706. For high-cost repairs: precision 0.500, recall 0.862, F1 0.633 (a model that flags every repair gets an F1 of about 0.455). It finds 94 of 109 high-cost repairs but also flags 94 normal ones, which suits a "cases to review" use.

**Main drivers:** repair category (Accident Damage, Batteries, Tires, A/C, Radiator, Windshield and Engine & Transmission raise the odds; Fluids, Diagnostics and Suspension & Steering lower them) and description length.

## Dashboard

`Dashboard/` holds the Power BI report. Page 1, *Spend Overview*, shows total repairs, total spend, median and average cost, the high-cost share, a Pareto of spend by category, the top 10 trucks, the monthly trend and spend by make, with slicers for make, category, cost tier and period.

## Project structure

```
Fleet-Maintenance-Analytics/
├── Dashboard/        Power BI report
├── Data Processed/   repairs_clean.csv (final cleaned dataset)
├── Dataset/          raw challenge files
├── Notebooks/        Preprocessing, EDA, Model
├── Reports/          written outputs
├── requirements.txt
└── README.md
```

## Limitations and open points

- The high-cost share rises over time (25% train, 27% validation, 29% test), so performance drops on the newest data.
- The model uses a training-set threshold (769.23$) while the dataset and dashboard use the full-data threshold (809.50$). The team should agree on one definition.
- Keyword-based categories are approximate: a multi-job invoice gets one category, and a few source categories look wrong (for example mudflap or bumper repairs filed under Tires).
- Coefficients for very small categories (Accident Damage, Body & Frame, Regen) are unstable.
- May 2024 and May 2025 are partial months.
- `Dataset/repairs_final.csv` is an earlier version of the cleaned data and is replaced by `Data Processed/repairs_clean.csv`.