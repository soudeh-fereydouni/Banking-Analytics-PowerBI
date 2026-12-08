# Banking Analytics | Power BI & Python

An end-to-end business intelligence portfolio project that analyzes banking transactions, customer accounts, loans, and branch performance. The project combines data preparation, relational modeling, DAX calculations, interactive reporting, and independent validation using Python.

**Author:** Soudeh Fereydouni · [LinkedIn](https://www.linkedin.com/in/soudehfereydouni)

## Business objectives

- Monitor transaction amounts, volumes, and year-over-year changes.
- Understand account balances, account types, and customer segments.
- Analyze loan principal, lending trends, interest rates, and loan status.
- Compare branch performance and geographic distribution.
- Provide interactive reporting with transparent data-quality limitations.

## Tools and technologies

- **Power BI Desktop:** interactive reports, data modeling, visualizations
- **Power Query (M):** ETL, data cleaning, transformation, parameterized CSV connections
- **DAX:** KPI measures, filter context, time intelligence, dynamic insights
- **Python, Pandas, Jupyter Notebook:** independent source-to-report validation
- **CSV:** relational source datasets

## Report overview

| Metric | Result |
| --- | ---: |
| Total transaction amount | $123.96M |
| Total transactions | 49,500 |
| Average transaction amount | $2,504.15 |
| Total accounts | 1,651 |
| Customers with accounts | 862 |
| Total account balance | $81.04M |
| Total loans | 330 |
| Total loan principal | $17.09M |
| Average interest rate | 8.94% |
| Active branches | 50 |

### 1. Transaction overview

Tracks transaction value and volume, transaction-type distribution, annual trends, and dynamic business insights.

![Transaction overview](screenshots/01_overview.png)

### 2. Accounts and customers

Explores account types, customer segments, account balances, and account-opening trends.

![Accounts and customers](screenshots/02_accounts_customers.png)

### 3. Loan analysis

Analyzes loan principal by year, account type, customer type, and loan status, alongside average loan amount and interest rate.

![Loan analysis](screenshots/03_loans.png)

### 4. Branch and geographic analysis

Compares branch rankings by transaction amount and volume, geographic distribution, monthly activity, and branch-level performance.

![Branch analysis](screenshots/04_branches.png)

## Report documentation

The following page-level documents explain the business objectives, business questions answered, KPI definitions, visualizations, interactive features, key findings, and data quality considerations.

| Report page | Documentation |
| --- | --- |
| Transaction overview | [Overview — transaction performance and annual trends](documents/01_overview.md) |
| Accounts and customers | [Account balances and customer segmentation](documents/02_accounts_customers.md) |
| Loan analysis | [Loan portfolio, lending trends and status](documents/03_loans.md) |
| Branch and geographic analysis | [Branch performance, drillthrough and tooltips](documents/04_branches.md) |

## Interactive report features

### Drillthrough

Users can navigate from branch-level visuals to detailed transaction records and branch-specific KPIs.

![Branch drillthrough](screenshots/05_branch_drillthrough.png)

### Custom report tooltip

Hovering over a branch displays its name, city, transaction amount, volume, and average transaction amount.

![Branch tooltip](screenshots/06_branch_tooltip.png)

### Dynamic insights and time intelligence

DAX measures identify the leading transaction type and its share of total transaction value. Selecting a single year displays year-over-year growth when comparable data is available. Conditional formatting distinguishes positive and negative changes.

![Dynamic insights](screenshots/08_dynamic_insights.png)

The report also includes page navigation, slicers, cross-filtering, cross-highlighting, and reset-filter bookmarks.

## Data source & acknowledgments

This project uses the Synthetic Finance Dataset — Customers, Accounts, Loans & Transactions (50k+ rows), originally published by TestDataBox on Kaggle.

- **Original dataset:** [Finance Fraud and Loans Dataset – TestDataBox](https://www.kaggle.com/datasets/testdatabox/finance-fraud-and-loans-dataset-testdatabox)
- **Dataset acquisition source:** [Financial Database SQL Analysis Project – Nour Hatem](https://github.com/nour-hatem/Financial-Database-SQL-Analysis-Project)
- **Dataset license:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
- **Data privacy:** According to the original publisher, the dataset is 100% synthetic and contains no real personal or sensitive data.

Errors and anomalies were intentionally introduced by the dataset publisher to simulate real-world data quality challenges.

The source data was cleaned, transformed, and modeled for banking analytics. Modifications include duplicate removal, data type corrections, missing-value handling, data validation, and analytical transformations.

The Power BI reports, analytical data model, DAX measures, interactive visualizations, and Python-based validation were independently developed by Soudeh Fereydouni for educational and professional portfolio purposes. The original dataset remains licensed under CC BY 4.0; this dataset license does not establish a license for the independently developed project files.

## Data preparation and modeling

Source CSV files were imported into Power Query and transformed through duplicate removal, data-type conversion, column renaming, date handling, and referential integrity checks. Missing dates were retained where appropriate to preserve overall financial totals.

The relational model connects transactions, accounts, customers, loans, branches, and supporting lookup tables. It uses one-to-many relationships, primarily single-direction filtering, separate date dimensions for transaction dates, account-opening dates, and loan start dates, and role-playing address tables for customers and branches. The originating-account relationship is active, while the destination-account relationship is inactive.

A `DataFolderPath` parameter centralizes the CSV source directory, making it easier to relocate the project without individually editing each file path.

![Power BI data model](screenshots/07_data_model.png)

## Independent data validation

Python and Pandas were used in a Jupyter Notebook to independently reconcile source data with Power BI results. Validation included duplicate detection, record counts, distinct counts, financial aggregations, and selected analytical breakdowns.

| Dataset | Original rows | Duplicate rows removed | Cleaned rows |
| --- | ---: | ---: | ---: |
| Transactions | 50,000 | 500 | 49,500 |
| Accounts | 1,667 | 16 | 1,651 |
| Loans | 333 | 3 | 330 |

The cleaned transaction amount of **$123,955,500.49** matched the Power BI total. Baseline KPIs across the four main report pages were reconciled with Python calculations.

## Key findings

- Deposits represent the largest share of transaction value: **30.37%**, or approximately $37.65M.
- Business accounts are the largest account category by count (360) and total balance ($17.40M).
- Active loans account for approximately 72.66% of total loan principal; overdue loans represent 9.78%.
- Branch 47 leads by transaction amount ($2.67M), while Branch 50 leads by transaction volume (1,058 transactions).
- Transaction value increased by approximately 0.15% in 2022 compared with 2021.

## Data quality and limitations

- The dataset is synthetic, with deliberately introduced errors and anomalies. Results illustrate analytical methods rather than actual banking performance.
- 990 cleaned transaction records have missing transaction dates, and six loan records have missing start dates. These records contribute to overall totals but cannot be assigned to a dated trend.
- Transaction activity declines sharply after 2023. Recent-year data coverage should be verified before interpreting this as an actual business decline.
- Geographic locations are based on available address information and map geocoding; locations may be approximate.
- Findings describe the simulated dataset and should not be generalized to the banking industry.

## Project structure

```text
Banking_Analytics_Project/
├── README.md
├── data/          # Source CSV files (CC BY 4.0)
├── documents/     # Page-level business and analytical documentation
│   ├── 01_overview.md
│   ├── 02_accounts_customers.md
│   ├── 03_loans.md
│   └── 04_branches.md
├── notebooks/     # Python validation notebook
├── powerbi/       # Power BI report (.pbix)
└── screenshots/   # Report previews and data model
```

## How to run the project

1. Download or clone the repository.
2. Open `Banking_Analytics_Portfolio.pbix` from the `powerbi` folder using Power BI Desktop.
3. Select **Home → Transform data → Edit parameters** (or open Power Query and select **Manage Parameters**).
4. Set `DataFolderPath` to the absolute path of the local `data` folder, including the trailing backslash (`\`).
5. Apply the changes and refresh the report.
6. Open the validation notebook in the `notebooks` folder using Jupyter. Install Pandas if needed (`pip install pandas`), verify its data paths, and run the cells in order.

## Skills demonstrated

Data cleaning and ETL · Data quality assessment · Relational data modeling · Power Query · DAX · Time intelligence · KPI reporting · Business intelligence · Interactive report design · Python/Pandas validation · Analytical storytelling

