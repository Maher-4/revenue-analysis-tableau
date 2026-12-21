# Revenue Analysis Dashboard (Tableau)

How revenue is distributed across customer gender, age range, region, state, product category, month and payment method.

![Dashboard](images/dashboard.png)

The dashboard, as built in Tableau.

## What is in this repo

```
Revenue_Analysis.twb   the Tableau workbook: eight worksheets and the dashboard built on them
images/dashboard.png   a screenshot of the dashboard
```

The worksheets are:

| Worksheet | Shows |
| --- | --- |
| %Revenue per Gender | share of revenue by customer gender |
| Percentage of Revenue per Region | share of revenue by region |
| Revenue per Age range | revenue by customer age band |
| Revenue per Category per Gender | revenue by product category, split by gender |
| Revenue per State | revenue by state |
| Revenue per month | revenue by month |
| Revenue per payment method | revenue by payment method |
| Total Revenue | the headline total |

All eight sit on one dashboard, `Revenue Analysis Dashboard (2)`.

## Data

The workbook's connection points at a single file, `sales_2020-21.csv`, the 2020-21 sales extract with the customer age, gender, region, state, item category, month and payment method fields the worksheets use. That file is 88.6 MB, so it is not in this repository.

A `.twb` file stores the workbook definition only; the data stays in the CSV. To open the workbook with its data, put `sales_2020-21.csv` next to `Revenue_Analysis.twb` (or anywhere, then repoint the connection) and open the workbook in Tableau Desktop or the free Tableau Public app. Without the CSV the worksheets open empty, because there is nothing cached in a `.twb`.

## What it answers

Revenue concentration by customer segment and by geography, the monthly shape of the year, and which payment methods carry the money. The screenshot above is the dashboard with all eight panels in place: region, gender, age range, a state map, month, category by gender and payment method, with the total in the top right corner. The workbook carries 36 categorical filters across its worksheets, on fields including region, state, gender, category and month, so the dashboard can be read by segment and by geography rather than only in total.

## Opening it

1. Install Tableau Desktop or Tableau Public (free).
2. Put `sales_2020-21.csv` in the same folder as `Revenue_Analysis.twb`.
3. Open the `.twb`. If Tableau asks for the data source, point it at the CSV.

## Notes

The project's written README in Drive describes this as the final deliverable of the Tableau project; the data extract belongs to the assignment and is not redistributed here.
