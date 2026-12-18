# Peloton Customer Churn Analysis

## Project Overview

This project analyzes customer subscription and workout activity data to
identify churn patterns, understand customer behavior, and discover
factors influencing customer retention.

The objective is to understand why customers leave and identify
opportunities to improve customer engagement and retention.

## Tools & Technologies

-   Python
-   Pandas
-   Google Colab
-   Exploratory Data Analysis (EDA)

## Dataset

The project uses two datasets:

-   **Subscriptions:** 4,200 subscriber records.
-   **Usage:** 30,525 usage records after removing duplicates.
-   **Customer-month records:** 31,789 records created for monthly churn
    analysis.

## Data Cleaning & Preparation

-   Removed 160 duplicate usage records.
-   Standardized inconsistent subscription plan labels.
-   Validated churn flags against cancellation dates.
-   Restructured customer data into monthly records to measure churn
    fairly across different signup dates.

## Key Findings

1.  **Monthly Churn:** Identified an overall monthly churn rate of 5.6%.
2.  **Subscription Plans:** Monthly subscribers had a 7.5% monthly churn
    rate compared to 3.0% for annual subscribers.
3.  **Customer Engagement:** Customers with zero workouts in their first
    month had a 9.4% subsequent monthly churn rate, compared to 3.2% for
    customers completing six or more workouts.
4.  **Annual Renewals:** Found that 54.9% of annual subscribers left at
    their 12-month renewal.

## Business Recommendations

-   Improve onboarding to encourage new members to complete their first
    workouts.
-   Introduce retention campaigns for low-usage annual subscribers
    before renewal.
-   Review subscription and promotional pricing strategies.

## Project Structure

``` text
peloton-customer-churn-analysis/
│
├── data/
│   ├── subscriptions.csv
│   └── usage.csv
│
├── peloton_churn_analysis.ipynb
└── README.md
```

## How to Run the Project

1.  Clone or download this repository.
2.  Open `peloton_churn_analysis.ipynb` in Google Colab.
3.  Upload the `data` folder containing both CSV files to the Colab
    session.
4.  Make sure the folder structure is preserved.
5.  Run all notebook cells sequentially.

### Dataset Loading

``` python
import pandas as pd

subscriptions = pd.read_csv("data/subscriptions.csv")
usage = pd.read_csv("data/usage.csv")
```

## Conclusion

This analysis highlights the importance of customer engagement,
subscription duration, and renewal behavior in understanding customer
churn. The findings provide actionable insights to improve customer
retention and subscription performance.
