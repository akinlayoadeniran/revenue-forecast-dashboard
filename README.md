# Revenue Forecast Dashboard

A 3-month sales forecast using Python, shown in a Power BI dashboard.

![Dashboard](Screenshot%202026-12-27%20at%2012.34.32.png)

## What I did
- Grouped 300 fictional 2024 orders into monthly revenue
- Trained a linear regression model on the 12 months
- Forecast January to March 2025
- Built the dashboard in Power BI Service (on a Mac)

## Results
- Average trend: about €173 more revenue per month
- Forecast total for January to March 2025: about €13,740

## Limitations
Only 12 months of data, with large swings between months, so treat the
forecast as a rough guide. The slicer did not filter the chart when I tested it.

## Tools
Python, pandas, scikit-learn, Google Colab, Power BI
