# Signal or Noise? A Retail Sales EDA

Oasis Infobyte Internship | Data Analytics, Level 1  
**Author:** Himanshuraj Nimse

A heatmap can make almost any dataset look like it has a story. This project explores retail sales and then tests whether one tempting pattern, age-based category preference, is more than chance.

## Dataset

"Retail Sales Dataset" from Kaggle: 1,000 transactions from 2023, with date, customer ID, gender, age, product category, quantity, price and total amount.

## What's inside

- Data inspection, cleaning and descriptive statistics
- Monthly and quarterly sales trends
- Customer age and gender breakdown
- Units sold and revenue by category
- Correlation heatmap
- Age-category affinity and weekday-category revenue
- Shuffle test and recommendations

## Key findings

- Q4 was the strongest quarter (126,190) and Q3 the weakest (96,045).
- May was the best month and September the worst.
- The three categories earn similar revenue (31.5% to 34.4%).
- Age preferences looked real in the heatmap, but the shuffle test found no evidence for them (p = 0.521).
- No customer appears twice, so retention can't be analysed.

## Limitations

The data covers about one year and has no product names or purchase times, so top products are compared at category level only.

## How to run

1. Download the dataset from Kaggle and place `retail_sales_dataset.csv` in this folder.
2. Set `PATH = "retail_sales_dataset.csv"` in the notebook.
3. Install the requirements: `pip install -r requirements.txt`
4. Open the notebook: `jupyter notebook retail_sales_eda.ipynb`

## Tech stack

Python, pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook
