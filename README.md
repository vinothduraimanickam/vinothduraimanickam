# Hi, I’m Vinoth Duraimanickam 👋

**Open to junior roles in database engineering, SQL development and ETL testing**

[LinkedIn](https://www.linkedin.com/in/vinothduraimanickam) · [Email me](mailto:vinothduraimanickam@gmail.com)

## What I work on

I design relational databases and write SQL to answer business questions. I especially enjoy figuring out why a report looks wrong. Did a join count an order twice? Did a row disappear during import?

In MySQL, I’ve built a database from CSV files and written **100+ SQL queries** for sales analysis. I used foreign keys to enforce relationships, window functions to compare results, and `EXPLAIN` to check how indexes affected query plans.

## How I check the data

Here’s a small example. Before calculating sales totals, I’d check whether any order items are missing a matching order.

```sql
SELECT i.order_id, COUNT(*) AS unmatched_items
FROM order_items AS i
WHERE NOT EXISTS (
    SELECT 1 FROM orders AS o
    WHERE o.order_id = i.order_id
)
GROUP BY i.order_id;
```

If the query returns rows, I’d check the source files and import steps before trusting the totals.

## Toolbox

| Area | Tools and techniques |
| --- | --- |
| Database development | MySQL, SQL Server, views, stored procedures |
| Data quality | Constraints, data validation, ETL testing |
| Analysis and reporting | SQL, Excel, Power BI |
| Collaboration | Git, GitHub, Jira |

**Currently learning** · Python fundamentals, data warehousing and Apache Spark
