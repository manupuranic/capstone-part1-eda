# Customer Churn EDA Audit

## Project Objective

This is Part 1 of the churn project. The goal here is not to build a model yet. It is to get a clear
picture of the data first: understand each table, run data-quality checks, explore how customers
behave, and write down churn-risk patterns that are backed by the numbers. Later parts use these
findings as a starting point.

## Dataset

The dataset contains 2,400 customers and related transaction,
support, engagement, and churn records.

The analysis uses seven raw files:

- `customers.csv` - one row per customer, basic profile and signup details
- `orders.csv` - one row per order line, full purchase history
- `support_tickets.csv` - one row per support ticket
- `web_events_snapshot.csv` - web and app activity per customer over 30 days
- `churn_labels.csv` - the churn target and the train/validation/test split
- `rfm_modeling_snapshot.csv` - a pre-built feature table, one row per customer
- `intervention_history.csv` - last campaign and CRM priority per customer

The snapshot date is 2025-09-30. Churn is defined by `churn_next_60d`, which marks whether a customer
made no purchase in the 60 days after the snapshot. Anything dated after the snapshot is treated as
future data and is not used for analysis.

The CSV files live in the `data-package/` folder.

## Repository Structure

- `eda_audit.ipynb` - the main notebook. Loads and joins the tables, runs the data-quality audit,
  does the exploratory analysis with charts, and lists the churn-risk hypotheses.
- `data_quality_report.md` - a written summary of the data-quality issues found and how to handle
  each one.
- `business_memo.md` - a short, non-technical memo of the main findings for a retention or marketing
  reader.
- `requirements.txt` - the Python packages needed to run the notebook.
- `outputs/charts/` - the chart images saved by the notebook.

## Key Findings

- Recency is the clearest churn signal. Customers who had not ordered in 180+ days churned at 91.4%,
  against 11.7% for those who ordered within 30 days.
- Customers with no orders in the last 180 days churned far more often (91.4%) than those with 3 or
  more orders (16.2%).
- Low-spend customers churned more than high-spend customers (75.7% in the lowest spending quarter vs
  20.7% in the highest).
- Website and app inactivity lines up closely with churn (88.4% for customers not seen in 30+ days vs
  18.7% for those seen in the last 7 days).
- Loyalty membership shows some retention benefit. Top tiers churned less (Platinum 37.1%, Gold
  40.8%) than not-enrolled customers (48.3%).
- Returns and support activity showed little relationship with churn.

## Data Quality Notes

- 12 order rows have IDs ending in `_DUP`. They are exact copies of real orders and need to be
  dropped before counting orders or revenue.
- 1,872 order rows are dated after the snapshot. These must be filtered out before building any
  feature, or they would leak future information.
- A missing `loyalty_tier` (about 57.8% of customers) means the customer never enrolled in the
  loyalty programme, not that data is missing. It should be kept as a "Not Enrolled" category.
- The CRM intervention fields (priority bucket and last campaign sent) may carry hints about churn
  that were already known when they were recorded. They should be reviewed before use in a model.

## How to Run

1. Create a virtual environment:

   ```bash
   python -m venv .venv
   ```

   Activate it:

   ```bash
   # Windows
   .venv\Scripts\activate
   # macOS / Linux
   source .venv/bin/activate
   ```

2. Install the requirements:

   ```bash
   pip install -r requirements.txt
   ```

3. Open the notebook and run it top to bottom:

   ```bash
   jupyter notebook eda_audit.ipynb
   ```

   Make sure the `data-package/` folder with the CSV files is in the same directory as the notebook.

## Deliverables

- `eda_audit.ipynb` - EDA and data-quality notebook
- `data_quality_report.md` - data quality report
- `business_memo.md` - business memo

## Author

Prepared by: Manu Puranic V
