# Data Quality Report

## Overview

This report covers the data quality checks I ran on the seven raw files in the dataset package before
starting any analysis or modelling. All checks were run in `eda_audit.ipynb` (Section 2). The files
reviewed:

- `customers.csv` (2,400 rows, one per customer)
- `orders.csv` (10,009 rows, one per order line)
- `support_tickets.csv` (1,921 rows, one per ticket)
- `web_events_snapshot.csv` (2,400 rows, one per customer)
- `churn_labels.csv` (2,400 rows, one per customer)
- `rfm_modeling_snapshot.csv` (2,400 rows, one per customer)
- `intervention_history.csv` (2,400 rows, one per customer)

The snapshot date is 2025-09-30. Any data after that date is treated as future information and is not
used for features.

I logged 18 issues in total. None of them are broken data. Most are either expected business states
(for example, a customer who never joined the loyalty programme) or known challenges built into the
dataset on purpose.

## Summary of Findings

| Issue Type | Count | Severity |
| ---------- | ----- | -------- |
| Missing values | 4 | Low |
| Duplicate records | 1 | Medium |
| Post-snapshot order rows (date/leakage) | 1 | High |
| Outliers | 6 | Low to Medium |
| Leakage verification / risk | 5 | Low to High |
| Primary key violations | 0 | None |
| Join / foreign key mismatches | 0 | None |
| Invalid values | 0 | None |

## Missing Values

Only four columns have missing values. All of them are explainable.

- **customers.csv -> loyalty_tier**
  - 1,386 of 2,400 rows missing (57.8%)
  - Why it matters: missing here means the customer never enrolled in the loyalty programme, not that
    data is lost. Treating it as missing would throw away that meaning.
  - Treatment: fill with "Not Enrolled" and use as its own category.

- **customers.csv -> skin_type**
  - 401 of 2,400 rows missing (16.7%)
  - Why it matters: this is a self-reported field, so a blank means the customer chose not to share
    it. Filling it with the most common value would invent a preference.
  - Treatment: fill with "Unknown" and keep as its own category. Do not impute.

- **orders.csv -> rating**
  - 80 of 10,009 rows missing (0.8%)
  - Why it matters: a blank rating means the customer did not rate that order. Including blanks in an
    average would distort it.
  - Treatment: leave out blank ratings when calculating average ratings.

- **rfm_modeling_snapshot.csv -> loyalty_tier**
  - 1,386 of 2,400 rows missing (57.8%)
  - Why it matters: these are the same not-enrolled customers carried over from customers.csv.
  - Treatment: same as above. Fill with "Not Enrolled" if this column is used as a model feature.

I also checked whether loyalty_tier and skin_type are missing for the same customers. They are not.
The share of customers missing skin_type is about the same (around 16.5% to 16.9%) whether or not
loyalty_tier is missing, so the two gaps are unrelated.

## Duplicate Records

- No full duplicate rows in any of the seven files.
- 12 order rows in orders.csv (0.1%) have an order_id ending in `_DUP`.
- Each `_DUP` row is an exact copy of an existing order. They match on customer_id, order_date,
  category, quantity, gross_amount, discount_pct, delivery_days, and returned.
- They affect 11 customers (one customer has two).
- Impact: if these rows are kept, Rs 7,928.05 of revenue would be counted twice, and order counts
  per customer would be too high.
- Treatment: drop any row where order_id ends in `_DUP` before any order calculation.

## Outliers

I used the IQR method (1.5 times the interquartile range) to flag outliers. I did not remove any of
them. They are real values, and several of them are useful signals for later parts of the project.

- **orders.csv -> gross_amount**
  - 429 of 8,137 pre-snapshot orders above the upper bound (5.3%), max Rs 24,789.38.
  - These match the high-value orders that the dataset notes describe as intentional.
  - Keep. Tree-based models handle this scale. A log transform is only needed if a distance-based
    model is used later.

- **rfm_modeling_snapshot.csv -> monetary_180d**
  - 85 of 2,400 customers above the upper bound (3.5%), max Rs 6,982.41.
  - These are high-spending customers, which matter for the RFM work in Part 2.
  - Keep.

- **rfm_modeling_snapshot.csv -> recency_days**
  - 67 of 2,400 customers above the upper bound (2.8%), max 562 days.
  - These are customers who have not ordered in a long time, which is useful for churn work.
  - Keep.

- **orders.csv -> delivery_days**
  - 3 of 8,137 orders above the upper bound (0.04%), max 11 days.
  - Keep. Too few to matter.

- **support_tickets.csv -> resolution_hours**
  - 9 of 1,921 tickets above the upper bound (0.5%), max 74.6 hours.
  - Keep. Slow resolutions may be worth looking at later.

- **rfm_modeling_snapshot.csv -> sessions_30d**
  - 27 of 2,400 customers above the upper bound (1.1%), max 25 sessions.
  - Keep. These are very active customers, not errors.

Overall: keep all outliers, document them, and revisit only if a later model needs scaling.

## Date and Leakage Checks

**Date checks**

- All date columns parse with no errors.
- The four snapshot_date columns are all set to 2025-09-30.
- No customer has an order or a support ticket dated before their signup date.

**Post-snapshot orders (High severity)**

- 1,872 of 10,009 order rows (18.7%) are dated after the snapshot, up to 2025-11-29.
- These rows exist only to explain how the churn label was built. Using them as features would leak
  future information into the model.
- Treatment: filter orders to order_date on or before 2025-09-30 as the first step. The notebook does
  this through the `orders` variable.

**Leakage verification on rfm_modeling_snapshot**

I rebuilt a few of the pre-made features from the raw pre-snapshot data to check they were built
correctly.

- recency_days and days_since_signup matched exactly (0 of 2,400 different).
- monetary_180d matched for 2,399 of 2,400 customers (99.96%). One customer (CUST01295) differs by
  Rs 9,676.20, likely a single returned-order edge case.
- ticket_count_90d matched for 2,390 of 2,400 customers (99.6%). The 10 small differences show no
  clear pattern.

These checks suggest the modelling snapshot respects the snapshot date and is safe to use for Parts 3
and 4.

**Intervention history concerns (Medium severity)**

- `manual_priority_bucket` is the CRM team's own high/medium/low priority label. It may have been set
  using the same behaviour we are studying, so it could give the model an unfair hint. Safe for
  Part 1 and Part 2, but it should be tested against the churn label before being used as a feature.
- `last_campaign_received` and `last_campaign_cost` record the last campaign sent before the snapshot.
  If campaigns were sent because a customer already looked at risk, these columns could carry that
  hint backwards. Same advice: safe for Parts 1 and 2, test before using in Part 3.

**Target columns (High severity)**

- `churn_next_60d` is the target. It must never be used as an input.
- `split` is the train/validation/test assignment and should be used as given, not regenerated.

## Join Validation

All joins start from customers.csv (2,400 customers, the full universe) and use customer_id.

- Every order, ticket, web-event, churn-label, RFM-snapshot, and intervention row links to a real
  customer. No orphan rows and no orphan customer_ids in any of the seven files.
- All primary keys are unique: customer_id in the five customer-grain files, order_id in orders, and
  ticket_id in support_tickets.
- support_tickets covers 1,247 of 2,400 customers (52.0%). This is expected, because not every
  customer has raised a ticket. The other customers correctly show no tickets after the join.

No mismatches were found.

## Recommended Actions

Apply these before modelling:

- Drop order rows where order_id ends in `_DUP`.
- Filter orders to order_date on or before 2025-09-30.
- Fill loyalty_tier with "Not Enrolled" and skin_type with "Unknown"; keep both as categories.
- Leave out blank ratings when calculating average ratings.
- Keep all outliers; only apply scaling or a log transform if a later model needs it.
- Never use churn_next_60d as a feature; use the given split as it is.
- Test manual_priority_bucket, last_campaign_received, and last_campaign_cost against the churn label
  before using any of them as features in Part 3.
