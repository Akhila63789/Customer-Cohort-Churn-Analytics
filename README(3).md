# Customer Cohort & Churn Analytics

## Project Overview

This project analyzes customer retention and churn behavior using the
**IBM Telco Customer Churn** dataset. It segments customers by tenure,
contract type, payment method, and monthly charges to identify customer
groups with a higher likelihood of leaving.

## Objectives

-   Calculate the overall customer churn rate.
-   Group customers into tenure cohorts.
-   Compare churn across contract types and payment methods.
-   Examine the relationship between monthly charges and churn.
-   Identify high-risk customer segments.
-   Present findings through interactive Power BI visuals and Python
    analysis.

## Tools & Technologies

-   **Power BI Desktop** -- interactive report and dashboard
-   **Python** -- Pandas for data analysis and Plotly for visualizations
-   **Excel** -- data inspection and basic analysis

## Dataset

**IBM Telco Customer Churn dataset**

The dataset contains customer information such as tenure, contract,
payment method, monthly charges, services, and churn status.

Dataset source: [IBM Telco Customer Churn dataset on
Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

Download the dataset and place the CSV file in the project data folder.
Check the dataset's license and usage terms before redistribution.

## Suggested Project Structure

``` text
customer-cohort-churn-analytics/
│
├── data/
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
│
├── notebooks/
│   └── customer_churn_analysis.ipynb
│
├── powerbi/
│   └── customer_churn_dashboard.pbix
│
├── images/
│   └── dashboard_preview.png
│
├── README.md
└── requirements.txt
```

## Analysis Workflow

1.  Load the Telco Customer Churn CSV dataset.
2.  Inspect the data types, missing values, and duplicate records.
3.  Clean and prepare the data. Convert `TotalCharges` to a numeric
    field where necessary.
4.  Calculate the baseline churn rate.
5.  Create tenure cohorts such as:
    -   0--12 months
    -   13--24 months
    -   25--36 months
    -   37--48 months
    -   49--60 months
    -   61--72 months
6.  Compare churn across month-to-month, one-year, and two-year
    contracts.
7.  Analyze churn by payment method, monthly charges, and service usage.
8.  Highlight potentially high-risk segments, such as fiber-optic
    customers without tech support.
9.  Build charts in Python and an interactive Power BI report.

## Key Metric

**Churn Rate (%)**

``` text
Churn Rate = (Number of Churned Customers / Total Customers) × 100
```

Useful measures include: - Total Customers - Churned Customers -
Retained Customers - Churn Rate (%) - Retention Rate (%) - Average
Tenure - Average Monthly Charges

Retention Rate can be calculated as:

``` text
Retention Rate (%) = 100 − Churn Rate (%)
```

## Suggested Visualizations

-   KPI cards for total customers, churned customers, churn rate, and
    retention rate
-   Tenure cohort chart showing churn or retention by cohort
-   Stacked bar chart comparing churn by contract type
-   Churn breakdown by payment method
-   Heatmap of churn by tenure cohort and contract type
-   Monthly charges distribution by churn status
-   Service-level comparison, including tech support and internet
    service

## Expected Insights

The analysis should answer questions such as: - Which tenure cohorts
have the highest churn rate? - Are month-to-month customers more likely
to churn? - Which payment methods are associated with higher churn? -
How do monthly charges differ between churned and retained customers? -
Which combinations of internet service and support services deserve
further attention?

Use the actual dataset results to write at least five evidence-based
findings. Do not assume a segment is high-risk until the analysis
confirms it.

## Python Setup

Install the required packages:

``` bash
pip install pandas plotly jupyter
```

## How to Run

1.  Download the dataset from the source link.
2.  Place the CSV file in the `data/` folder.
3.  Open `notebooks/customer_churn_analysis.ipynb` in Jupyter Notebook.
4.  Run the analysis cells.
5.  Open the Power BI file in Power BI Desktop and refresh the data
    source.
6.  Add your dashboard screenshots to the `images/` folder.

## Project Status

In progress.

## Author

Add your name, course, and institution here if you want to include them
in the repository.
