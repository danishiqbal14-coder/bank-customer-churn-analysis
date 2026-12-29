# Customer Churn Analysis: Sterling Trust Bank

An interactive Power BI dashboard that analyses which bank customers leave, which stay, and how churn differs by geography, gender, age, credit card category and tenure.

## Objective

- Measure overall churn and retention
- Compare customer segments to see where churn is concentrated
- Track churn and retention month by month

## Dashboard Pages

### 1. Customer Churn Overview
- KPIs: Total Customers, Total Exited Customers, Churn Rate, Retention Rate
- Average tenure (months) of exited customers
- Churn rate by gender
- Monthly churn rate trend
- Customers and churn rate by geography and activity status
- Filters: Year, Month

![Customer Churn Overview](screenshots/01_overview.png)

### 2. Customer Demographics
- Customers by geography and credit card category
- Customer distribution by gender
- Exited customers by credit card category
- Filters: Geography, Gender

![Customer Demographics](screenshots/02_demographics.png)

### 3. Churn Factors Analysis
- Churn rate matrix: geography by gender
- Top 10 exited customers by estimated salary
- Average tenure by gender and customer status
- Exited vs retained customers by geography and by age
- Filters: Credit Card Category, Gender

![Churn Factors Analysis](screenshots/03_churn_factors.png)

### 4. Retention Analysis
- KPIs: Total Retained Customers, Retention Rate
- Retained customers by gender
- Monthly retention rate trend
- Exits by credit card category
- Retained customers and retention rate by geography and gender
- Filters: Year, Gender

![Retention Analysis](screenshots/04_retention.png)

## Data Model

The model has a main `Bank_Churn` table with supporting tables: `CustomerInfo`, `Geography`, `Gender`, `CreditCard`, `ActiveCustomer`, `Exit Customer` and `Date Master`. Measures are kept in a separate `Calculation` table.

## Tools Used

- Power BI Desktop
- DAX (measures such as churn rate, retention rate and average tenure)
- Data modelling

## How to Open

1. Install [Power BI Desktop](https://www.microsoft.com/en-us/download/details.aspx?id=58494).
2. Download or clone this repository.
3. Open `Customer_Churn_Analysis_Sterling_Trust_Bank.pbix`.

## Repository Structure

```
├── Customer_Churn_Analysis_Sterling_Trust_Bank.pbix
├── README.md
└── screenshots/
    ├── 01_overview.png
    ├── 02_demographics.png
    ├── 03_churn_factors.png
    └── 04_retention.png
```
