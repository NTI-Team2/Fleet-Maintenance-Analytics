# Fleet Maintenance Analytics

**Maintenance Costs & High-Cost Repair Patterns** — Team 2, Fleet Analytics Challenge.

## Business question

> Where is the company spending the most on maintenance, and which repair cases deserve closer attention?

## Answer to the business question

**Where is the company spending the most?** Tires (21.8%), PM (16.4%) and Engine & Transmission (14.6%) account for about 53% of the 1.34M$ spent. Spend is also concentrated in a few trucks: the top 3 (0138, 0254, 0134) each cost over 41K$.

**Which repair cases deserve closer attention?**
- 135 repairs (7.3% of all repairs) are statistical outliers and account for 39.9% of the spend. In Engine & Transmission and Radiator, about 76% and 80% of the category spend comes from outliers.
- 23 of them are flagged for manual review because the amount looks high for the description (about 114K$ in total). They are listed in the dashboard page *Cases to Review*.
- The classifier flags high-cost repairs (above 809.50$) and finds about 86% of them on unseen data, so it can be used to prioritize new repairs for review.

## Recommended areas for further investigation

A high-cost classification does not mean a repair was unnecessary. These are suggestions for review, not conclusions.

1. **Engine & Transmission and Radiator:** 29 and 16 outlier repairs make up about 76% and 80% of their category spend (about 147K$ and 73K$). Check what drove these repairs (replacement vs repair, warranty, repeated failures).
2. **Tires:** the largest category (21.8% of spend, about 291K$) with 26 outlier repairs. Check purchasing and tire replacement practices.
3. **Top trucks (0138, 0254, 0134):** each cost over 41K$. Review their repair history and decide whether further repairs are justified.
4. **The 23 flagged cases (about 114K$):** ask for itemized invoices where the description is vague (for example "truck repair") or too small for the amount (mudflap, mirror, fairing latches, windshield).
5. **Invoice and data quality:** 585 repairs had no category and many descriptions are vague. Requiring a category and a clear description on each invoice would make future spend analysis easier.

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
- **Split:** time-based 60 / 20 / 20 (train 1,110, validation 370, test 371). The target is the `high_cost` column (809.50$), the same definition used in the dataset and the dashboard.
- **Features:** `repair_category`, `make`, `odometer`, `word_count`, `job_types_count`, `month` (cyclic encoding).
- **Models compared** (time-series cross-validation, `class_weight="balanced"`): Logistic Regression, Decision Tree, Random Forest.

| Model | CV F1 | Validation F1 | Validation ROC AUC |
|---|---|---|---|
| Logistic Regression | 0.476 | 0.669 | 0.863 |
| Random Forest | 0.525 | 0.642 | 0.876 |
| Decision Tree | 0.501 | 0.497 | 0.780 |

**Chosen model:** Logistic Regression (best validation F1, easy to explain). The Random Forest has a slightly higher AUC on validation, but the difference is small.

**Test result:** ROC AUC 0.81, accuracy 0.701. For high-cost repairs: precision 0.476, recall 0.863, F1 0.613 (a model that flags every repair gets an F1 of about 0.43). It finds about 88 of 102 high-cost repairs but also flags about 97 normal ones, which suits a "cases to review" use.

**Main drivers:** repair category (Accident Damage, Batteries, Tires, Radiator, A/C, Windshield and Engine & Transmission raise the odds; Fluids, Body & Frame, Diagnostics and Sensors & Electrical lower them) and description length. Mileage and month have little effect.

A high-cost label means "above the 75th percentile", not that the repair was unnecessary.

## Dashboard

`Dashboard/` holds the Power BI report with two pages:

- **Spend Overview:** total repairs, total spend, median and average cost, the high-cost share, a Pareto of spend by category, the top 10 trucks, the monthly trend and spend by make, with slicers for make, category, cost tier and period.
- **Cases to Review:** the 23 repairs flagged in `needs_review`, sorted by amount, with the review reason and the description.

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

- The high-cost share rises over time (about 24% train, 25% validation, 27.5% test), so performance drops on the newest data.
- Keyword-based categories are approximate: a multi-job invoice gets one category, and a few source categories look wrong (for example mudflap or bumper repairs filed under Tires).
- Coefficients for very small categories (Accident Damage, Body & Frame, Regen) are unstable.
- May 2024 and May 2025 are partial months.
- `Dataset/repairs_final.csv` is an earlier version of the cleaned data and is replaced by `Data Processed/repairs_clean.csv`.