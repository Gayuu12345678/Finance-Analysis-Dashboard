# Finance Analysis Dashboard \| Power BI

## Project Overview

The **Finance Analysis Dashboard** is an interactive Power BI project
designed to help a financial organization monitor transaction
performance, customer behaviour, fees, taxes, and regional trends.

The dashboard brings key financial metrics into one place so that
management and business stakeholders can track performance, compare
results across dimensions, and make more informed decisions.

## Business Problem

The organization needs a centralized way to understand:

-   Overall transaction growth and financial performance
-   Monthly transaction amount trends
-   Successful, failed, and pending transactions
-   Contribution from different customer segments
-   State-wise financial performance
-   Transaction-type performance
-   Customer participation by gender
-   Year-over-Year (YoY) changes

## Project Objectives

-   Monitor important financial KPIs.
-   Identify high-performing customer segments and states.
-   Understand transaction patterns and monthly trends.
-   Track fees and taxes generated through transactions.
-   Explore customer demographics and segment contribution.
-   Support data-driven financial and operational decisions.

## Dataset

The project uses two CSV datasets:

  ------------------------------------------------------------------------------------------
  File                         Description                      Records               Fields
  ---------------------------- ------------------- -------------------- --------------------
  `finance_transactions.csv`   Transaction-level                 50,069                   15
                               information,                             
                               including dates,                         
                               amounts, fees,                           
                               taxes, transaction                       
                               types, channels,                         
                               status, and                              
                               risk-related fields                      

  `customers.csv`              Customer details,                  5,000                   11
                               demographics,                            
                               location,                                
                               occupation,                              
                               segment, income,                         
                               and joining date                         
  ------------------------------------------------------------------------------------------

### Key fields

**Transactions** - `transaction_id`, `transaction_date` - `account_id`,
`customer_id` - `transaction_type`, `channel`, `merchant_category` -
`amount`, `fee_amount`, `tax_amount`, `currency` - `transaction_status`,
`is_fraud`, `risk_score`, `reference_no`

**Customers** - `customer_id`, `fisrt_name`, `second_name` - `gender`,
`date_of_birth` - `city`, `state`, `occupation`, `customer_segment` -
`annual_income`, `join_date`

The `customer_id` field is available in both datasets and can be used to
relate transaction records to customer information.

## Key Performance Indicators (KPIs)

The business requirements specify the following main KPIs:

1.  **Total Amount** -- total transaction amount processed, with YoY
    comparison.
2.  **Total Transactions** -- total number of transactions, with yearly
    volume comparison.
3.  **Average Transaction Value** -- average amount per transaction.
4.  **Total Fees** -- total fees collected from transactions.
5.  **Total Tax** -- total tax generated from transactions.

## Dashboard Analysis

The business requirements define these visual analyses:

  -----------------------------------------------------------------------
  Analysis                Suggested visual        Purpose
  ----------------------- ----------------------- -----------------------
  Total Amount by Month   Line / Area chart       Identify monthly
                                                  trends, spikes, and
                                                  drops

  Amount by Transaction   Donut chart             Compare Success,
  Status                                          Failed, and Pending
                                                  transaction amounts

  Amount by Customer      Horizontal bar chart    Compare Retail,
  Segment                                         Premium, SME,
                                                  Corporate, and Wealth
                                                  segments

  Amount by State         Horizontal bar chart    Compare financial
                                                  performance across
                                                  states

  Transaction Type        Matrix / Heatmap        Compare amount, fees,
  Analysis                                        tax, and transaction
                                                  count by transaction
                                                  type

  Amount by Gender        Donut chart             Understand transaction
                                                  contribution by gender
  -----------------------------------------------------------------------

The Power BI report contains two pages: **Overview Analysis** and
**Transactions**.

## Interactive Filters

The business requirements specify dynamic filtering by:

-   Year
-   Dynamic Measure
-   Occupation
-   Category

The report also includes a dedicated Transactions page for
transaction-level analysis.

## Tools & Technologies

-   **Power BI** -- dashboard development and interactive reporting
-   **CSV** -- source datasets
-   **Power BI data model** -- connecting customer and transaction
    information for analysis

## Project Workflow

1.  **Understand business requirements** -- identify the management
    questions, KPIs, and analysis dimensions.
2.  **Explore the datasets** -- review the customer and transaction
    fields and understand how the datasets relate.
3.  **Prepare the data model** -- use the common `customer_id` field to
    connect customer details with transaction records.
4.  **Build KPIs** -- develop measures for transaction amount,
    transaction count, average transaction value, fees, and taxes.
5.  **Create visualizations** -- build charts and tables for monthly,
    regional, segment, status, transaction-type, and gender analysis.
6.  **Add interactivity** -- provide slicers and filters to support
    exploration across business dimensions.
7.  **Review the report** -- check that visuals and KPIs communicate the
    required business information.

## Business Value

The dashboard is intended to help stakeholders:

-   Monitor transaction and financial performance.
-   Compare customer segment and state contributions.
-   Track transaction status and operational performance.
-   Understand how fees and taxes contribute to financial activity.
-   Explore customer demographics and transaction patterns.
-   Make better-informed business decisions.

## Repository Structure

``` text
Finance-Analysis-Dashboard/
│
├── Finance Analysis dashboard.pbix
├── finance_transactions.csv
├── customers.csv
├── Business requirement.docx
└── README.md
```

## How to Use

1.  Clone or download this repository.
2.  Open `Finance Analysis dashboard.pbix` using Microsoft Power BI
    Desktop.
3.  If Power BI requests the source files, update the data source paths
    to the locations of `finance_transactions.csv` and `customers.csv`.
4.  Refresh the data if required.
5.  Explore the Overview Analysis and Transactions pages using the
    available filters.

## Dashboard Screenshots

### 1. Overview Analysis

![Overview Analysis](screenshots/Overview%20Analysis.png)

### 2. Transaction Analysis

![Transaction Analysis](screenshots/Transaction%20Analysis.png)

## Notes

-   The KPI definitions and required analyses are based on the project's
    business requirements document.
-   Dataset record counts and field names are based on the supplied CSV
    files.
-   Before making the repository public, verify that customer names,
    dates of birth, income, and other potentially identifying
    information are anonymized or otherwise appropriate to share.

## Author

**Gayatri Marathe**\
Aspiring Data Analyst

Interested in data analytics, business intelligence, SQL, Python, Excel,
and Power BI.

------------------------------------------------------------------------

If you find this project useful, feel free to explore the repository and
share your feedback.
