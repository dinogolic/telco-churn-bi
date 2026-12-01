# Telco Customer Churn Analysis – Power BI

Analysis of customer churn for a telecom operator: how many customers we lose, who leaves, and what it costs.

## Data
IBM Telco Customer Churn dataset (7,043 customers, 21 columns) – [Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

## What I did
- Data cleaning in Power Query (data types, locale, missing values, tenure groups)
- DAX measures: churn rate, churned customers, lost monthly revenue
- 4-page interactive report: Overview, Who leaves, Cost of churn, Conclusions

## Key findings
- 26.5% of customers churned, representing ~$139K in lost monthly revenue
- Month-to-month contracts churn at 42.7% vs ~3% for two-year contracts
- The first year is critical: 48% of new customers leave vs 9.5% after 4 years
- Higher risk: fiber optic (42%), electronic check (45%), no tech support (31%)

## Recommendations
- Incentives to move from monthly to yearly contracts
- Onboarding program and free tech support in the first 12 months
- Promote automatic payment methods
- Proactively contact customers flagged in the "At-risk customers" table

## Screenshots
![Overview](pregled.png)
![Who leaves](ko_odlazi.png)
![Cost of churn](koliko_kosta.png)

## Tools
Power BI Desktop, Power Query, DAX
