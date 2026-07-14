# Fintech Transactions Analysis

Exploratory data analysis and visualization of a fintech transaction dataset
using Python, pandas, and seaborn — covering data cleaning, visualization,
outlier detection, and correlation analysis.

## Dataset

30 transaction records with the following fields: Transaction ID, User ID,
transaction date/time, transaction type (Payment, Transfer In/Out,
Withdrawal, Refund, Deposit), amount, payment mode (UPI, NetBanking, Card),
fee, international flag, risk score, and merchant.

## What the analysis covers

**Part A — Data Visualization**
- Bar chart of transaction volume by payment mode (UPI, NetBanking, Card)
- Monthly transaction trend (total amount by month)
- Scatter plot of transaction amount vs. hour of day, segmented by
  transaction type
- Box plot of transaction amount distribution

**Part B — Exploratory Data Analysis**
- Descriptive statistics across all fields (`df.describe()`)
- Outlier detection using the IQR (interquartile range) method on
  transaction amount
- Correlation heatmap across amount, fee, hour, risk score, and
  international-transaction flag
- Identification of high-risk transactions (risk score > 60) and the
  highest-fee transactions by merchant

## Key observations

- Transaction amount and fee are almost perfectly correlated (0.96),
  as expected since fees typically scale with transaction size
- Risk score is also strongly correlated with transaction amount (0.96),
  suggesting the risk model weights transaction size heavily
- No statistical outliers were found in transaction amounts using the IQR
  method on this dataset
- Highest-fee transactions were concentrated among a handful of merchants
  (Axis Bank, Amazon, PhonePe, Paytm, Flipkart)

## Tech stack

Python, pandas, NumPy, Matplotlib, Seaborn — run in Jupyter Notebook.

## Notes

This was built as a practice project on a small (30-row) sample dataset to
work through a full EDA workflow — cleaning, visualization, outlier
detection, and correlation analysis. The same approach and code would scale
to a larger, real transaction dataset with the same column structure.
