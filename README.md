# IT Expenditure Analysis (Power BI)

## Problem
Actual IT spending differed from the planned and forecasted budgets. This project looks at where the differences are and what could be causing them.

## Tools
Power BI Desktop, Power Query, DAX

## Steps
1. Loaded two Excel sheets (`Data` and `Future Data`) and appended them into one table.
2. Set data types and added a month number to sort months correctly.
3. Checked data quality. Blank values were kept because a row often holds only one of Actual, Forecast or Plan. Repeated rows were kept because there is no transaction ID to confirm they are errors.
4. Created DAX measures for totals and variances.
5. Built two dashboard pages: Overview and Variance.

## Dashboard

### Overview
![Overview page](images/overview.png)

### Variance
![Variance page](images/variance.png)

## Key findings (full year)
- Actual spend was 866.4M against a plan of 900.4M: 34.0M (3.8%) under.
- Actual spend was 24.1M (2.7%) under the forecast of 890.5M.
- The USA was 38.5M under plan.
- Depreciation & Amortization was 20.0M under plan.
- Internal Labor was 14.8M under plan, while External Labor was 4.1M over.
- December was 21.5M over plan.

## Possible reasons (to be confirmed with finance)
- Asset purchases may have been delayed, lowering depreciation.
- Some planned positions may not have been filled.
- December may include year-end purchases or late billing.

## Recommendations
- Review actual vs plan every month and explain large differences.
- Update the forecast regularly.
- Check that costs are recorded in the correct category.

## Limitation
Forecast is identical to Actual from January to June, so forecast accuracy can only be judged from July.
