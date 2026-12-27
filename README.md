# Smart Expense Analyzer

## Project Overview

Smart Expense Analyzer is a Python-based data analysis project designed to analyze personal spending patterns using fictional expense data.

The project uses 300 simulated transactions across seven expense catgories from January to March 2026.

It helps user undestand spending habits, identify unusual expenses, monitor monthly budgets, and receive rule-based spending recommedations.

This project was developed to practice data cleaning, exploratory data analysis(EDA), data visualizations, and python programming.


## Technologies Used

- **Python:** Data processing and analyis
- **pandas:** Data cleaning, grouping and aggregation
- **Matplotlib:** Data visualization and dashboard creation
- **Jupyter Notebook:** Interactive analysis and documentation


## Dataset Description

The project uses a synthetic dataset containing 300 expense transactions from January to March 2026.

## Dataset Features

- **transaction_id:** Unique identifier for each transaction.
- **date:** Date of transaction.
- **category:** Expense category.
- **amount_npr:** Transaction amount in Nepalese Rupees.
- **description:** Brief description of the expense.

### Expense Categories

1. Food
2. Transport
3. Shopping
4. Bills
5. Rent
6. Health
7. Entertainment


**Note:** All transactions are fictional and were generated for educational and portfolio purposes.

## Project Features

### 1. Date Cleaning
- Checked missing values and duplicate records.
- Converted dates into datetime format.

### 2. Exploratory Date Analysis(EDA)
- Analyzed total and average expenses.
- Compared spending across categories, days, and months.
- Calculated monthly spending percentage changes.

### 3. Outlier Detection

- Applied global and category-wise IQR methods.
- Identified 26 potential outliers using global IQR.
- Found no outliers using category-wise IQR.

### 4. High-Spending Warning System
- Identified days when spending exceeded three times the average daily spending.
- Generated warnings for three high-spending days.

### 5. Budget Tracking
- Compared monthly expenses against a fictional budget of NPR 90,000.
- Identified months exceeding the budget.

### 6. Spedning Recommedations
- Generated rule-based recommedations when category spending increased by more than 50%.

### 7. Data Visualization
- Created charts for monthly spending , category-wise expenses, spending trends and budget comparisons.
- Combined key visualizations into a dashboard.


## Key Findings

- Total spending across 300-transactions: NPR 295,867.
- February had the highest monthly spending: NPR 100,468.
- Shopping was the highest-spending category.
- Shopping expenses increased by 87.40% in March.
- Global IQR identified 26 potential outliers, while category-wise IQR identified none.
- All three months exceeded the fictional NPR 90,000 monthly budget.
- The warning system identified three high-spending days.


## How to Run

1. Download or clone this repository.
2. Install the required python libraries:

    pip install pandas numpy matplotlib jupyter

3. Open Jupyter notebook
    
    jupyter notebook

4. Open 'final_analysis.ipynb'.
5. Run the notebook cells in order to explore the analysis, visualizations and recommedations.

**Note:** The dataset `expenses_300.csv` is stored in the
`data/` directory. Ensure the notebook loads the dataset
using the correct relative path.



## Conclusion 

Smart Expense Analyzer demonstrates how Python and data analysis techniques can be used to understand spending patterns.

The project includes data data cleaning, exploratory data analysis, oulier detection, budget tracking, spending recommedations, and data visualizations.

Through this project, i streghthened my practical skills in Python, pandas, Matplotlib and date interpretation.

This project was developed for learning and portfolio purposes using synthetic expense data.

