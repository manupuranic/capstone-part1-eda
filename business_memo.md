# Business Memo

## Subject

Key findings from customer churn exploratory analysis

## Executive Summary

We reviewed behaviour for all 2,400 customers as of 30 September 2025, looking at who stopped buying
in the following 60 days. Just under half of customers churned in that window (47.0%). Churn is
closely tied to how recently and how often a customer buys: customers who had gone quiet were far
more likely to leave, while frequent and recent buyers mostly stayed. Spending level and loyalty
membership also lined up with retention, while things like returns and support contact showed almost
no link to churn.

## Key Findings

1. Customer inactivity is the biggest churn risk.
   - Customers whose last purchase was 180+ days ago: 91.4% churn.
   - Customers who bought within the last 30 days: 11.7% churn.
   - Churn passes the halfway mark once a customer has not bought in about 90 days.

2. How often a customer buys matters.
   - Customers with no orders in the last 180 days: 91.4% churn.
   - Customers with 3 or more orders in that period: 16.2% churn.
   - 302 customers (12.6% of the base) placed no orders at all in the last 180 days.

3. Website and app activity tracks churn closely.
   - Customers not seen on web or app for 30+ days: 88.4% churn.
   - Customers who visited in the last 7 days: 18.7% churn.
   - This activity is visible even between purchases, so it can flag risk early.

4. Low-spend customers are much more likely to churn.
   - Lowest spending quarter of customers: 75.7% churn.
   - Highest spending quarter: 20.7% churn.

5. Loyalty membership lines up with better retention.
   - Platinum members: 37.1% churn. Gold: 40.8%.
   - Customers not enrolled: 48.3%. Silver: 48.8%.
   - 57.8% of customers are not enrolled in the loyalty programme at all.

6. Acquisition channel differences are small.
   - Highest churn channels: Google Search 50.4%, Instagram 49.9%.
   - Lowest: Organic 39.8%, Referral 42.2%.
   - The gap between channels is about 10 points, much smaller than the gaps above.

7. Returns and support contact showed little link to churn.
   - Customers with returns: 46.8% churn. Without returns: 47.0%.
   - Customers with 2 or more support tickets churned slightly less (40.8%) than those with one
     (50.3%).

## Recommended Investigation Areas

- Look at customers whose last purchase was more than 90 days ago, since this is where churn climbs
  sharply.
- Review what reactivation contact, if any, the 302 customers with no recent orders have received.
- Look into why low-spend customers drop off so quickly compared with higher-spend customers.
- Check how web and app inactivity could be used as an early warning, given how closely it follows
  churn.
- Review the loyalty programme, since the large not-enrolled group churns more than the top tiers.

## Notes

- These findings are exploratory. They describe patterns in past data and do not yet prove cause.
- No predictive model has been built yet. That work comes in a later part of the project.
- Some intervention fields, including the CRM priority bucket and last campaign sent, may carry hints
  about churn that were already known when they were recorded. These should be reviewed before they
  are used in any model.
