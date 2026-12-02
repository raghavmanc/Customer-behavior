# Customer Behaviour Analysis

An interactive Power BI dashboard that analyzes the purchasing behaviour of 3,400+ customers across $567K in revenue. The data is stored in a MySQL database and loaded into Power BI for analysis.

![Customer Behaviour Dashboard](dashboard.png)

## Business questions

The dashboard answers questions a retail or sales team would ask:

- Which customer segments (gender, age group) generate the most revenue?
- Which product categories and items sell best, and how are they rated?
- Which payment methods do customers prefer?
- How does revenue change by season?
- How do shipping choices relate to customer count and average spend?
- How do discounts and subscriptions affect purchasing behaviour?

## Key metrics

| Metric | Value |
|---|---|
| Total customers | 3,421 |
| Unique items | 30 |
| Average rating | 3.65 |
| Total revenue | $566.94K |
| Average spend | $165.72 |

These figures reflect the view filtered to non-subscribed customers.

## Dashboard features

- **KPI cards:** total customers, unique items, average rating, total revenue, and average spend
- **Revenue breakdowns:** by gender, product category, payment method, season, and age group
- **Shipping analysis:** total customers and average spend for each shipping type
- **Item table:** revenue and average review rating for each item
- **Filters:** category, discount status, and subscription status, which update every visual on the page

## Tech stack

- **MySQL** for data storage and querying (joins, stored procedures)
- **Power BI** for data modelling, DAX measures, and visualization

## Repository contents

| File | Description |
|---|---|
| `<your-file>.pbix` | Power BI dashboard file |
| `<your-file>.sql` | MySQL scripts used to prepare the data |
| `<your-file>.csv` | Source dataset |
| `dashboard.png` | Dashboard screenshot |

## How to run it

1. Clone this repository.
2. Create the database by running the SQL script in MySQL.
3. Open the `.pbix` file in Power BI Desktop.
4. If prompted, update the data source to point to your MySQL server.

## Author

**Raghav Bhardwaj**
[LinkedIn](https://www.linkedin.com/in/raghav42bhardwaj) | [GitHub](https://github.com/raghavmanc)
