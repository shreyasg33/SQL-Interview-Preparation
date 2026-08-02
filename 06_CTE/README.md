# Common Table Expressions (CTE)

## 📖 What is a CTE?

A Common Table Expression (CTE) is a temporary named result set that exists only during the execution of a single SQL statement.

It helps simplify complex queries by breaking them into smaller, readable, and reusable logical steps.

Think of a CTE as creating a temporary virtual table before writing the final query.

---

# 🎯 Why do Businesses use CTEs?

Businesses use CTEs to:

- Improve query readability
- Break large SQL queries into logical steps
- Avoid writing the same subquery multiple times
- Build reports with multiple calculations
- Implement recursive queries

---

# Syntax

```sql
WITH CTE_Name AS
(
    SELECT ...
)
SELECT *
FROM CTE_Name;
```

---

# Example

```sql
WITH High_Balance_Customers AS
(
    SELECT Customer_ID,
           Customer_Name,
           Account_Balance
    FROM Customers
    WHERE Account_Balance > 50000
)

SELECT *
FROM High_Balance_Customers;
```

---

# Banking Business Scenario

The bank wants to identify premium customers with balances greater than ₹50,000 and use them in multiple calculations.

Instead of repeating the same query several times, create a CTE once and reuse it.

---

# Multiple CTEs

SQL allows multiple CTEs in a single query.

```sql
WITH Branch_Total AS
(
    SELECT Branch_ID,
           SUM(Account_Balance) AS Total_Balance
    FROM Customers
    GROUP BY Branch_ID
),

Branch_Average AS
(
    SELECT Branch_ID,
           AVG(Account_Balance) AS Avg_Balance
    FROM Customers
    GROUP BY Branch_ID
)

SELECT *
FROM Branch_Total bt
JOIN Branch_Average ba
ON bt.Branch_ID = ba.Branch_ID;
```

---

# Recursive CTE

Recursive CTEs reference themselves.

Used for:

- Organization hierarchy
- Employee reporting structure
- Category hierarchy
- Bill of materials
- Tree structures

### Syntax

```sql
WITH CTE_Name AS
(
    Anchor Query

    UNION ALL

    Recursive Query
)

SELECT *
FROM CTE_Name;
```

---

# Difference between CTE and Subquery

| CTE | Subquery |
|------|----------|
| More readable | Can become complex |
| Reusable within the query | Repeated if used multiple times |
| Better for breaking large queries | Better for small queries |
| Supports recursion | Does not support recursion |

---

# Difference between CTE and Temporary Table

| CTE | Temporary Table |
|------|-----------------|
| Exists only during query execution | Exists for the session |
| No physical storage | Stored in tempdb |
| Cannot create indexes | Indexes can be created |
| Best for readability | Best for large ETL processes |

---

# Business Examples

## Example 1

Find customers whose balance is above the branch average.

```sql
WITH Branch_Avg AS
(
    SELECT Branch_ID,
           AVG(Account_Balance) Avg_Balance
    FROM Customers
    GROUP BY Branch_ID
)

SELECT c.Customer_Name,
       c.Account_Balance,
       b.Avg_Balance
FROM Customers c
JOIN Branch_Avg b
ON c.Branch_ID = b.Branch_ID
WHERE c.Account_Balance > b.Avg_Balance;
```

---

## Example 2

Generate a report in multiple logical steps.

Instead of writing one huge SQL query, divide it into multiple CTEs.

---

# Best Practices

✅ Use meaningful CTE names.

✅ Break complex logic into multiple CTEs.

✅ Use CTEs for readability.

✅ Prefer Temporary Tables for very large intermediate datasets.

---

# 💡Tips

Remember:

Subquery → Small problem

CTE → Large readable problem

Temp Table → Large reusable data

Recursive CTE → Hierarchical data

---

