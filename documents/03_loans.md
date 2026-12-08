# Loan Analysis

## Page objective

Analyze loan portfolio size, principal amounts, lending trends, interest rates and loan status across account and customer segments.

![Loans](../screenshots/03_loans.png)

## Business questions answered

-   How many loans are recorded?
-   What is the total loan principal and average loan amount?
-   What is the average interest rate?
-   How does total principal vary by loan start year?
-   Which account and customer types have the largest total loan principal?
-   How many loans are active, paid off or overdue?
-   What share of total principal is associated with each loan status?
-   How do average loan amounts and interest rates differ by status?

## Key performance indicators

  -------------------------------------------------------------------------------------------------
  KPI                                  All-data result Definition
  ----------------------- ---------------------------- --------------------------------------------
  Total Loans                                      330 Count of cleaned loan records

  Total Loan Principal                        \$17.09M Sum of recorded principal amounts

  Average Loan Amount                         \$51.78K Mean principal amount

  Average Interest Rate                          8.94% Arithmetic mean of recorded interest rates
  -------------------------------------------------------------------------------------------------

## Visualizations

-   **Total Principal by Start Year:** compares principal by loan origination year.
-   **Total Loan Principal by Account Type:** compares principal across account categories.
-   **Loan Principal Distribution by Status:** shows each status's share of recorded principal.
-   **Total Principal by Customer Type:** compares principal across customer segments.
-   **Loan Summary by Status:** displays counts, principal, average loan amount and average interest rate.

## Interactive features

Loan Start Year and Loan Status slicers support focused portfolio analysis. Reset Filters restores the default view.

## Key findings

-   Active loans account for 239 loans and 72.66% of recorded principal (\$12.41M).
-   There are 34 overdue loans, representing 9.78% of recorded principal (\$1.67M).
-   Business accounts have the largest total loan principal (approximately \$4.5M).
-   Large Enterprise customers have the largest total principal among customer segments (approximately \$6.3M).

## Data quality considerations

Some loans have missing start dates and recent-year coverage may be incomplete. Recorded principal is not necessarily outstanding balance or expected credit loss. The overdue principal share is not a default rate. The average interest rate is not principal-weighted.
