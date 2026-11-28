# SWYNEX Data Cleaning & Preparation — Cafe Sales Dataset

## Project Overview
This project is part of **Task 1** of my internship at **SWYNEX Technologies**. The objective was to audit, clean, and prepare a messy real-world-style sales dataset (`dirty_cafe_sales.csv`, 10,000 rows × 8 columns) for downstream analysis using **Python (Pandas & NumPy)**.

## Data Quality Issues Identified
- **Incorrect Data Types:** All 8 columns were stored as `object` (text), including numeric fields (`Quantity`, `Price Per Unit`, `Total Spent`) and `Transaction Date`.
- **Hidden Missing Values:** Placeholders like `"ERROR"`, `"UNKNOWN"`, and whitespace masked the true missing counts (e.g., `Item`: 969, `Quantity`: 479, `Price Per Unit`: 533, `Total Spent`: 502, `Payment Method`: 3,178, `Location`: 3,961, `Transaction Date`: 460).
- **Duplicate Check:** Verified exact row duplicates and duplicate `Transaction ID` values (0 duplicates found).

## Cleaning & Recovery Workflow
1. **Standardized Dirty Placeholders:** Stripped extra whitespace and converted `"ERROR"`, `"UNKNOWN"`, and empty strings to `NaN`.
2. **Duplicate Verification:** Applied `drop_duplicates()` on full rows and `Transaction ID`.
3. **Type Conversion:** Converted `Quantity`, `Price Per Unit`, and `Total Spent` to numeric, and `Transaction Date` to `datetime64[ns]`.
4. **Smart Domain & Math Recovery:**
   - Mapped fixed menu prices (`Item` → `Price Per Unit`) to recover missing unit prices.
   - Applied transaction math (`Total Spent = Quantity × Price Per Unit`) to recover missing `Quantity`, `Price Per Unit`, and `Total Spent` values accurately—reducing missing `Price Per Unit` from 533 to 6 and `Quantity`/`Total Spent` from ~500 to 23.
   - Recovered missing `Item` names using unique menu prices (`1.0` → Cookie, `1.5` → Tea, `2.0` → Coffee, `5.0` → Salad), reducing missing items from 969 to 480 without guessing ambiguous prices.
5. **Final Missing Value Handling:** Filled remaining categorical nulls (`Item`, `Payment Method`, `Location`) with `"Unknown"` to preserve data volume, dropped the remaining 4.86% rows missing unrecoverable numeric/date fields, and cast `Quantity` to `int64`.

## Before vs. After Summary
| Metric | Raw Dataset | Cleaned Dataset |
| :--- | :--- | :--- |
| **Total Rows** | 10,000 | 9,514 (95.14% retained) |
| **Missing Values** | 10,082+ (incl. `ERROR`/`UNKNOWN`) | 0 across all columns |
| **Numeric & Date Types** | All `object` | `int64`, `float64`, `datetime64[ns]` |
| **Duplicates** | 0 | 0 |

## Repository Structure
- `dirty_cafe_sales.csv` — Original raw dataset
- `cleaned_cafe_sales.csv` — Cleaned & analysis-ready dataset
- `cafe_sales_cleaning.ipynb` — Step-by-step Python cleaning notebook
- `README.md` — Documentation of findings and transformations
