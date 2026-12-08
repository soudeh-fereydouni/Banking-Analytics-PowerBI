# Transaction Performance Overview

## Page objective

Provide an overall view of transaction activity, transaction values, annual trends and transaction types across the banking dataset.

![Overview](../screenshots/01_overview.png)

## Business questions answered

-   What is the total value and number of transactions?
-   What is the average transaction amount?
-   How many distinct sending accounts participated in transactions?
-   How have transaction amounts and volumes changed over time?
-   Which transaction type contributes the highest total amount?
-   What percentage of transaction volume belongs to each transaction type?
-   How has transaction value changed compared with the previous year?

## Key performance indicators

  KPI                            All-years result Definition
  ---------------------------- ------------------ --------------------------------------
  Total Transaction Amount              \$123.96M Sum of transaction amounts
  Total Transactions                       49,500 Count of cleaned transaction records
  Average Transaction Amount           \$2,504.15 Mean transaction amount
  Unique Sending Accounts                   1,651 Distinct originating account IDs

## Visualizations

-   **Transaction Amount Trend by Year:** compares annual transaction values.
-   **Total Transaction Amount by Transaction Type:** compares monetary contributions by type.
-   **Transaction Volume by Year:** compares annual transaction counts.
-   **Transaction Volume Distribution by Type:** shows each type's share of transaction counts, rather than monetary value.

## Interactive features

The Year slicer filters the page. Reset Filters restores the default view. Dynamic insights identify the leading transaction type and its share of transaction value. Selecting a single year with a valid prior-year comparison displays the year-over-year change and a directional indicator.

![Dynamic insights for 2022](../screenshots/08_dynamic_insights.png)

## Key findings

-   Deposits account for \$37,647,877.22, or 30.37% of total transaction value.
-   Deposits represent 30.43% of transaction volume, followed by transfers (29.84%), withdrawals (29.71%) and payments (10.02%).
-   In 2022, transaction value was \$29.38M, up 0.15% from 2021. Transfers were the leading type by amount.

## Data quality considerations

The synthetic dataset contains missing transaction dates. Undated records contribute to overall KPIs but are not shown in the dated annual charts. Transaction activity declines sharply after 2023; data coverage must be verified before interpreting this as a business decline.
