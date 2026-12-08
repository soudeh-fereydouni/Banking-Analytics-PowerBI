# Branch and Geographic Analysis

## Page objective

Compare branch performance, transaction activity and geographic distribution, with the ability to investigate individual branches and their transactions.

![Branches](../screenshots/04_branches.png)

## Business questions answered

-   How many branches exist and how many have transaction activity?
-   What is the average transaction count and total transaction value per active branch?
-   Which ten branches have the highest transaction amounts?
-   Which ten branches have the highest transaction volumes?
-   Where is transaction activity geographically concentrated?
-   Which five cities have the highest total transaction amounts?
-   How does transaction value vary by calendar month?
-   How does an individual branch perform by year and transaction type?
-   Which individual transactions contribute to a selected branch's performance?

## Key performance indicators

  ----------------------------------------------------------------------------------------------------------------------------
  KPI                                                     All-data result Definition
  ------------------------------------------ ---------------------------- ----------------------------------------------------
  Total Branches                                                       50 Number of branches in the default view

  Active Branches                                                      50 Distinct branches with transaction activity

  Avg Transactions per Active Branch                                  990 Total transaction count divided by active branches

  Avg Transaction Amount per Active Branch                        \$2.48M Total transaction value divided by active branches
  ----------------------------------------------------------------------------------------------------------------------------

## Visualizations

-   **Top 10 Branches by Transaction Amount:** ranks branches by monetary value.
-   **Top 10 Branches by Transaction Volume:** ranks branches by transaction count.
-   **Transaction Amount by Branch Location:** maps geographic transaction activity.
-   **Top 5 Cities by Transaction Amount:** compares aggregate transaction values by city.
-   **Transaction Amount by Month:** compares calendar-month totals within the selected period.
-   **Branch Performance Summary:** compares branch counts, amounts and average transaction amounts.

## Interactive features

Transaction Year and Branch slicers support focused analysis. Reset Filters restores the default view.

### Branch drillthrough

The drillthrough page displays a selected branch's KPIs, annual transaction trend, transaction-type breakdown and transaction-level details. A back button returns users to the originating report page.

![Branch drillthrough](../screenshots/05_branch_drillthrough.png)

### Custom report tooltip

Hovering over a supported branch visual displays the branch name, city, total transaction amount, transaction count and average transaction amount.

![Branch tooltip](../screenshots/06_branch_tooltip.png)

## Key findings

-   Branch 47 (Santa Fe) leads by transaction value (\$2.67M), with 1,036 transactions and an average transaction amount of \$2,573.72.
-   Branch 50 leads by transaction volume (1,058 transactions).
-   Wausau leads the displayed city ranking with \$5.11M in transaction value.
-   January has the highest displayed calendar-month transaction value in the all-years view.

## Data quality considerations

Missing transaction dates affect annual and monthly analysis. Month totals combine the same calendar month across selected years and should not be interpreted as a continuous monthly time series. Map locations depend on the available address data and geocoding accuracy. Branch activity refers to recorded transactions, not an independently verified operational status.
