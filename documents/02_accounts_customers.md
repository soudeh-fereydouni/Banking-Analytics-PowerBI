# Account and Customer Analysis

## Page objective

Analyze the account portfolio, customer segments, account balances and account-opening trends.

![Accounts and customers](../screenshots/02_accounts_customers.png)

## Business questions answered

-   How many accounts are in the portfolio?
-   How many distinct customers hold the selected accounts?
-   What are the total and average account balances?
-   Which account types have the most accounts?
-   Which account types contribute the highest total balances?
-   Which account types have the highest average balances?
-   How many accounts were opened each year?
-   Which customer segments are most represented among account holders?

## Key performance indicators

  ----------------------------------------------------------------------------------------------------------------------
  KPI                                             All-data result Definition
  ---------------------------------- ---------------------------- ------------------------------------------------------
  Total Accounts                                            1,651 Count of accounts

  Customers with Selected Accounts                            862 Distinct customers associated with selected accounts

  Average Account Balance                             \$49,083.57 Mean account balance

  Total Account Balance                                  \$81.04M Sum of account balances
  ----------------------------------------------------------------------------------------------------------------------

## Visualizations

-   **Accounts by Account Type:** compares account counts across product categories.
-   **Total Balance by Account Type:** compares aggregate balances by account category.
-   **New Accounts by Year:** shows account openings by year.
-   **Customers by Customer Type:** compares distinct account holders by customer segment.
-   **Account Summary by Type:** combines counts, total balances and average balances for comparison.

## Interactive features

Opening Year and Account type slicers allow users to explore selected account cohorts and product categories. Reset Filters restores the default view. Page navigation connects this analysis to the other report pages.

## Key findings

-   Business accounts lead in count (360) and total balance (\$17.40M).
-   Payroll accounts have the highest average balance (\$50,461.20).
-   Large Enterprise is the largest customer segment among account holders (324 customers).
-   2020 has the highest displayed annual account openings (402).

## Data quality considerations

The customer KPI represents customers with selected accounts, not necessarily every customer in the customer master table. Account balances are reported as supplied in the dataset; opening-year filters select account cohorts rather than reconstruct historical balances. Recent-year opening counts should be interpreted with caution because dataset coverage may vary.
