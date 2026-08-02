## What is GROUP BY?

GROUP BY is used to group rows that have the same value in one or more columns. It allows us to summarize data for each group using aggregate functions such as COUNT(), SUM(), AVG(), MAX(), and MIN().

Businesses use GROUP BY to generate reports, analyze trends, and summarize large volumes of data for decision-making.

Example: A bank can group transactions by branch to calculate the total transaction amount handled by each branch.

## WHERE vs HAVING

Although both WHERE and HAVING are used to filter data, they work at different stages of query execution.

### WHERE

- Filters individual rows **before** grouping.
- Cannot use aggregate functions like SUM(), COUNT(), AVG().

Example:
```sql

SELECT Customer_Name,
       Account_Balance
FROM Customers
WHERE Account_Balance > 50000;
```

### HAVING

- Filters grouped data **after** GROUP BY.
- Can use aggregate functions.

Example:

```sql
SELECT Branch_Name,
       COUNT(Customer_ID) AS Total_Customers
FROM Customers
GROUP BY Branch_Name
HAVING COUNT(Customer_ID) > 100;
```

###**CHEATSHEET**

WHERE filters rows.

HAVING filters groups.
