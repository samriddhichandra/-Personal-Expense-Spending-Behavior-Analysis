Personal Expense & Spending Behavior Analysis

An exploratory data analysis (EDA) project built with Python, pandas, and matplotlib to clean raw personal finance logs, audit data quality issues, and uncover actionable spending patterns across expense categories.

 Problem Statement

Personal expense logs recorded manually often suffer from duplicate entries, missing amounts, and inconsistent text formatting. Without cleaning, these anomalies distort total expenditure and split spending across fragmented category labels.
This project addresses four core questions:
1. Data Quality: How many duplicate records, missing values, and formatting inconsistencies exist, and how can they be resolved without biasing financial totals?
2. Overall Spend: What is the true total expenditure and average transaction value over the recorded period?
3. Category Breakdown: Which spending categories drive the highest costs, and how is expenditure distributed across the budget?
4. Visual Summary: How can category-wise spending be visualized clearly to highlight opportunities for budget reduction?

 Tech Stack

• Language: Python 3
• Data Manipulation & Cleaning: pandas
• Data Visualization: matplotlib

 Methodology

1. Data Auditing & Deduplication: Inspected the raw dataset (60 records) for exact row duplicates (5 found) and verified transaction uniqueness across dates, descriptions, payment methods, and amounts.
2. Handling Missing Values: Identified 6 records with missing Amount entries. Dropped null amount rows rather than imputing averages to preserve exact financial accuracy, leaving 49 validated transactions.
3. Text Standardization: Normalized leading/trailing whitespace and inconsistent capitalization in the Category column (e.g., merging '  food', 'SHOPPING', and 'shopping' into 'Food' and 'Shopping').
4. Aggregation & Visualization: Grouped cleaned records by category to compute total spend, transaction counts, average transaction value, and percentage share, then plotted a ranked horizontal bar chart highlighting top discretionary spending areas.

Key Findings

• Total Expenditure: ₹46,660.00 across 49 valid transactions
• Average Transaction Value: ₹952.24
• Top Spending Categories:
	• Food: ₹11,943.00 (25.6% of total spend | 14 transactions)
	• Shopping: ₹9,948.00 (21.3% of total spend | 8 transactions)
	• Transport: ₹8,025.00 (17.2% of total spend | 11 transactions)
	• Utilities: ₹7,935.00 (17.0% of total spend | 5 transactions)
	• Entertainment: ₹4,873.00 (10.4% of total spend | 6 transactions)
	• Health: ₹3,936.00 (8.4% of total spend | 5 transactions)
• Actionable Insight: Food and Shopping together account for 46.9% of overall expenditure, making them the primary targets for monthly budget optimization.

 How to Run

1. Clone this repository:bash
git clone https://github.com/your-username/personal-expense-analyzer.git
cd personal-expense-analyzer
Use code with caution.
2. Install required dependencies:bash
pip install pandas matplotlib
Use code with caution.
3. Run the analysis script or Jupyter Notebook:bash
python expense_analysis.py
Use code with caution.
