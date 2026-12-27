# Data Analytics & Business Intelligence Portfolio

**Hanieh Farshi** · Senior Business Intelligence Analyst · [GitHub profile](https://github.com/haniehfarshi)

## Overview

I use SQL, Python and Power BI to investigate business questions, check data quality and explain what the results mean for a decision. These nine projects cover hotel stays, regional electronics sales, IT service performance, insurance charges, retail operations, subscription plans, public health reporting and film revenue.

**Where to start** · [Synthetic data and AI-assisted analysis](#hotel-guest-analysis) · [SQL and data validation](https://github.com/haniehfarshi/COVID-19-SQL-Analysis#dataset) · [Insurance analytics](https://github.com/haniehfarshi/US-Health-Insurance-Analysis#results) · [Retail operations](https://github.com/haniehfarshi/Coffee-Shop-Sales-Analysis#when-do-customers-spend-the-most)

## Professional focus

I focus on how teams define KPIs and compare performance. A useful report makes the denominator clear, explains which records were excluded and identifies what to check before acting on a finding.

## Portfolio projects

| # | Project | Area | Main deliverable | Repository | Preview |
|---|---|---|---|---|---|
| 1 | US Health Insurance | Insurance analytics | Comparison of medical charges across 1,338 records by smoking status, region, age and BMI | [GitHub](https://github.com/haniehfarshi/US-Health-Insurance-Analysis) | [Charts](https://github.com/haniehfarshi/US-Health-Insurance-Analysis#results) |
| 2 | Coffee Shop Sales | Retail operations | Hourly demand analysis across three stores to guide staffing and stock checks | [GitHub](https://github.com/haniehfarshi/Coffee-Shop-Sales-Analysis) | [Peak hours](https://github.com/haniehfarshi/Coffee-Shop-Sales-Analysis#when-do-customers-spend-the-most) |
| 3 | COVID-19 Reporting | SQL and data quality | Case and vaccination trends with a check for duplicate records across 85,171 location-date pairs | [GitHub](https://github.com/haniehfarshi/COVID-19-SQL-Analysis) | [Findings](https://github.com/haniehfarshi/COVID-19-SQL-Analysis#results-and-business-recommendations) |
| 4 | Netflix User Base | Product analytics | Comparison of subscription plans across 2,500 records in ten countries | [GitHub](https://github.com/haniehfarshi/Netflix-Userbase-Analysis) | [Plan mix](https://github.com/haniehfarshi/Netflix-Userbase-Analysis#subscription-mix) |
| 5 | Movie Revenue | Statistical analysis | Comparison of Pearson, Spearman and Kendall correlations across 5,421 films | [GitHub](https://github.com/haniehfarshi/Movie-Correlation-Analysis) | [Heatmap and regression](https://github.com/haniehfarshi/Movie-Correlation-Analysis#results) |
| 6 | Data Cleaning with Python | Data preparation | Three notebooks covering duplicate orders, contact records and job skill labels | [GitHub](https://github.com/haniehfarshi/Data-Cleaning-with-Python) | [Cleaning results](https://github.com/haniehfarshi/Data-Cleaning-with-Python#projects-at-a-glance) |
| 7 | IT Service Ticket Dashboard | Service operations | Power BI analysis of ticket volumes, resolution times and SLA performance | [Project](https://github.com/haniehfarshi/Power-BI-Projects/tree/main/IT-Service-Tickets) | [Dashboard](https://github.com/haniehfarshi/Power-BI-Projects/blob/main/IT-Service-Tickets/dashboard.webp) |
| 8 | US Electronics Sales | Regional sales analysis | Power BI comparison of sales per order, profit and product trends | [Project](https://github.com/haniehfarshi/Power-BI-Projects/tree/main/US-Electronics-Sales) | [Dashboard](https://github.com/haniehfarshi/Power-BI-Projects/blob/main/US-Electronics-Sales/dashboard.webp) |
| 9 | Hotel Guest Analysis | Synthetic data and AI-assisted analysis | Compared 100 synthetic bookings with 2,000 fictional source records to test how well the sample captured stay length | [GitHub](https://github.com/haniehfarshi/Hotel-Guest-Synthetic-Data-Analysis_with_AI) | [Download dashboard](https://github.com/haniehfarshi/Hotel-Guest-Synthetic-Data-Analysis_with_AI/raw/refs/heads/main/dashboard/index.html) |

## Hotel guest analysis

**Would a synthetic sample give hotel planners the same estimate of a typical stay?** I used Synthetic Data Vault (SDV) to generate bookings, then used ChatGPT to help build a Python notebook and an interactive dashboard.

Only 43 of 100 synthetic bookings had a checkout date after check-in. Applying the same rule to both datasets, I found a median stay of **21 nights in the sample versus 16 nights in the source**. That five-night gap is why I would check the booking dates and validate the estimate before using it for staffing.

[Generation notebook](https://github.com/haniehfarshi/Hotel-Guest-Synthetic-Data-Analysis_with_AI/blob/main/Create_Synthetic_Data_for_AI_Analysis.ipynb) · [Analysis notebook](https://github.com/haniehfarshi/Hotel-Guest-Synthetic-Data-Analysis_with_AI/blob/main/Hotel_Guests.ipynb) · [Original ChatGPT prompt](https://github.com/haniehfarshi/Hotel-Guest-Synthetic-Data-Analysis_with_AI#original-chatgpt-prompt) · [Download interactive dashboard](https://github.com/haniehfarshi/Hotel-Guest-Synthetic-Data-Analysis_with_AI/raw/refs/heads/main/dashboard/index.html)

## How I approach an analysis

1. **Define the decision.** For the coffee shops, I asked when extra counter coverage might be useful.
2. **Validate the data.** I reconciled revenue across five breakdowns, including store, month and product category. Each summed to $698,812.33.
3. **Compare patterns.** All three stores peaked during the 10 a.m. hour. Together, they generated 36.7% of sales between 8 and 11 a.m.
4. **Recommend a test.** I proposed trying overlapping shifts at one store and tracking wait times, orders per labour hour and labour cost before expanding the change.

[Explore the full coffee shop analysis](https://github.com/haniehfarshi/Coffee-Shop-Sales-Analysis)

## Technical skills

- **SQL Server** · Joins, aggregations, window functions, common table expressions, temporary tables and views
- **Python** · pandas, NumPy, Jupyter, Synthetic Data Vault (SDV), data profiling, text cleaning and exploratory analysis
- **Visualization** · Matplotlib, Seaborn and Plotly
- **Business intelligence** · Power BI, DAX, Power Query, Tableau, data modelling and KPI design
