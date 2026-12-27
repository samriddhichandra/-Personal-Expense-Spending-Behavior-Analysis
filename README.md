# Personal Expense & Spending Behavior Analysis

An exploratory data analysis (EDA) project that cleans raw expense logs, audits data quality and identifies spending patterns using Python, pandas and matplotlib.

## Problem Statement

Manually recorded expense logs often contain duplicate entries, missing amounts and inconsistent text formatting. Left uncorrected, these issues distort totals and fragment spending across multiple category labels.

This project answers four questions:

1. **Data quality:** How many duplicates, missing values and formatting inconsistencies exist, and how should they be handled?
2. **Overall spend:** What are the total expenditure and average transaction value?
3. **Category breakdown:** Which categories drive the most spending?
4. **Visualization:** How can category spending be presented to highlight savings opportunities?

## Dataset

`personal_expenses_raw.csv` is a practice dataset of 60 expense records in Indian rupees (₹), covering October–November 2026, with deliberately introduced quality issues.

## Tech Stack

| Purpose | Tool |
|---|---|
| Language | Python 3 |
| Data cleaning and analysis | pandas |
| Visualization | matplotlib |

## Methodology

1. **Deduplication:** Identified and removed 5 exact duplicate rows, leaving 55 records.
2. **Missing values:** Removed 6 records with no `Amount` value instead of imputing estimates, leaving 49 valid transactions.
3. **Text standardization:** Normalized whitespace and capitalization in `Category` (for example, `'  food'` → `Food`, `SHOPPING` → `Shopping`).
4. **Aggregation and visualization:** Calculated total spend, transaction count, average value and share of spend by category, then plotted a ranked horizontal bar chart.

## Key Findings

| Metric | Value |
|---|---|
| Total expenditure | ₹46,660.00 |
| Valid transactions | 49 |
| Average transaction value | ₹952.24 |

### Spending by Category

| Category | Total (₹) | Share | Transactions | Average (₹) |
|---|---:|---:|---:|---:|
| Food | 11,943 | 25.6% | 14 | 853.07 |
| Shopping | 9,948 | 21.3% | 8 | 1,243.50 |
| Transport | 8,025 | 17.2% | 11 | 729.55 |
| Utilities | 7,935 | 17.0% | 5 | 1,587.00 |
| Entertainment | 4,873 | 10.4% | 6 | 812.17 |
| Health | 3,936 | 8.4% | 5 | 787.20 |

**Insight:** Food and Shopping account for 46.9% of total spending, making them the first categories to review for budget reduction.

## Limitations

Totals exclude the 6 records with missing amounts, so they likely understate actual spending.

## Getting Started

```bash
git clone https://github.com/your-username/personal-expense-analyzer.git
cd personal-expense-analyzer
pip install pandas matplotlib
python expense_analysis.py
```
