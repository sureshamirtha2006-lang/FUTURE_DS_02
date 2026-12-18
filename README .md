# Customer Retention & Churn Analysis (Future Interns, Task 2)

## Objective
Find churn patterns, key retention drivers and customer lifetime trends for a subscription-based telecom business, and recommend ways to reduce customer loss.

## Data and tools
- Dataset: Telco Customer Churn (IBM version), 7,043 customers, 50 columns
- Tool: Microsoft Power BI Desktop (DAX measures, interactive dashboard)

## Preparation
- Added `Tenure Group` (0-12, 13-24, 25-48, 49-72 months) as a calculated column
- Measures: Total Customers, Churned Customers, Churn Rate = Churned / Total
- Blank ChurnReason / ChurnCategory values are customers who did not churn
- The dataset has no signup date, so the cohort view uses tenure groups
- Slicers: Contract and Internet Type

## Dashboard
![Dashboard](dashboard.png)

## KPIs
| Customers | Churned | Churn rate |
|---|---|---|
| 7,043 | 1,869 | 26.5% |

## Insights
1. Contract type matters most: Month-to-Month customers churn at 45.8%, One Year at 10.7% and Two Year at 2.5%.
2. New customers leave fastest: churn is 47.4% in the first 12 months and falls to 9.5% after 48 months.
3. Fiber Optic customers churn at 40.7%, against 18.6% for DSL and 7.4% for customers without internet.
4. Mailed Check (36.9%) and Bank Withdrawal (34.0%) users churn far more than Credit Card users (14.5%).
5. The top stated reasons are competitor devices (313), competitor offers (311) and the attitude of support staff (220).

## Recommendations
1. Offer discounts or benefits to move Month-to-Month customers to One or Two Year contracts.
2. Run an onboarding and check-in program for the first 12 months.
3. Investigate Fiber Optic service quality and pricing against competitors.
4. Encourage automatic credit card payments with a small incentive.
5. Match competitor device and plan offers for customers at risk, and train support staff on retention.

## Note
SatisfactionScore was not used as a churn driver because it appears to be collected after the customer decided to leave.
