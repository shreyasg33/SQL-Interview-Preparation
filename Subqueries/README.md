# SQL Subqueries

## 📖 What is a Subquery?

A subquery is a SQL query written inside another SQL query. It provides data or conditions that help the main query retrieve the required results.

Subqueries simplify complex problems by breaking them into smaller logical steps.

Think of it as asking one question first so the main query can make a better business decision.

---

# 🎯 Why do Businesses use Subqueries?

Businesses use subqueries when:

- A result depends on another query.
- Comparing values against calculated data.
- Finding highest/lowest values.
- Filtering based on aggregated results.
- Creating dynamic reports.

---

# 📚 Types of Subqueries

| Type | Description |
|------|-------------|
| Single Row | Returns only one value |
| Multiple Row | Returns multiple values |
| Multiple Column | Returns multiple columns |
| Correlated | Executes once for every row in the outer query |
| Nested | Subquery inside another subquery |

---

# 1️⃣ Single Row Subquery

Returns exactly one value.

### Syntax

```sql
SELECT column_name
FROM table_name
WHERE column_name = (
    SELECT ...
);
```

### Example

Find customers having the highest account balance.

```sql
SELECT Customer_Name,
       Account_Balance
FROM Customers
WHERE Account_Balance = (
    SELECT MAX(Account_Balance)
    FROM Customers
);
```

### Banking Business Scenario

Identify the customer with the maximum account balance.

---

# 2️⃣ Multiple Row Subquery

Returns multiple values.

Usually used with:

- IN
- ANY
- ALL

### Example

```sql
SELECT Customer_Name
FROM Customers
WHERE Branch_ID IN (
    SELECT Branch_ID
    FROM Branches
    WHERE City='Bangalore'
);
```

Business Scenario

Display customers belonging to Bangalore branches.

---

# 3️⃣ Multiple Column Subquery

Returns multiple columns.

Example

```sql
SELECT Employee_ID,
       Department_ID
FROM Employees
WHERE (Department_ID, Salary) IN
(
    SELECT Department_ID,
           MAX(Salary)
    FROM Employees
    GROUP BY Department_ID
);
```

Business Scenario

Find highest-paid employee in every department.

---

# 4️⃣ Correlated Subquery

A correlated subquery depends on the outer query.

It executes once for every row processed.

### Example

```sql
SELECT Customer_Name,
       Account_Balance
FROM Customers c
WHERE Account_Balance >
(
    SELECT AVG(Account_Balance)
    FROM Customers
    WHERE Branch_ID = c.Branch_ID
);
```

Business Scenario

Find customers whose balance is above the average balance of their own branch.

---

# 5️⃣ Nested Subquery

A subquery inside another subquery.

### Example

```sql
SELECT *
FROM Customers
WHERE Branch_ID =
(
    SELECT Branch_ID
    FROM Branches
    WHERE Manager_ID =
    (
        SELECT Employee_ID
        FROM Employees
        WHERE Employee_Name='Rahul'
    )
);
```

---

# Operators Used with Subqueries

## IN

Checks whether a value exists in a list.

```sql
SELECT *
FROM Customers
WHERE Branch_ID IN
(
    SELECT Branch_ID
    FROM Branches
);
```

---

## EXISTS

Checks whether at least one matching record exists.

Stops searching after finding the first match.

```sql
SELECT Customer_Name
FROM Customers c
WHERE EXISTS
(
    SELECT 1
    FROM Transactions t
    WHERE c.Customer_ID=t.Customer_ID
);
```

Business Scenario

Show customers who have made at least one transaction.

---

## NOT EXISTS

Returns rows having no matching records.

Business Scenario

Find customers who never made any transaction.

---

## ANY

Returns TRUE if the comparison matches at least one value.

Example

```sql
SELECT *
FROM Employees
WHERE Salary > ANY
(
    SELECT Salary
    FROM Employees
    WHERE Department_ID=10
);
```

---

## ALL

Returns TRUE only if the comparison satisfies all returned values.

Example

```sql
SELECT *
FROM Employees
WHERE Salary > ALL
(
    SELECT Salary
    FROM Employees
    WHERE Department_ID=10
);
```

---

# WHERE can Subqueries be Used?

Subqueries can be written inside:

- SELECT
- FROM
- WHERE
- HAVING
- INSERT
- UPDATE
- DELETE

---

# Correlated vs Non-Correlated

| Correlated | Non-Correlated |
|------------|----------------|
| Executes for every row | Executes only once |
| Depends on outer query | Independent query |
| Slower | Faster |
| Used for row-by-row comparison | Used for overall comparison |

---

# EXISTS vs IN

| EXISTS | IN |
|---------|----|
| Stops after first match | Reads complete result |
| Better for large datasets | Good for smaller datasets |
| Faster in many cases | Can be slower |

---

# Performance Tips

✅ Prefer EXISTS for checking existence.

✅ Avoid unnecessary nested subqueries.

✅ Index columns used in subqueries.

✅ Rewrite complex subqueries using JOINs when appropriate.

---

# Interview Questions

### Q1

What is a subquery?

---

### Q2

Difference between Correlated and Non-Correlated Subquery?

---

### Q3

Difference between EXISTS and IN?

---

### Q4

Can a subquery return multiple rows?

Answer:

Yes.

Use IN, ANY or ALL.

---

### Q5

Can a subquery be written inside SELECT?

Answer:

Yes.

---

# Learning Outcome

After completing this topic you should be able to:

- Understand different types of subqueries
- Use correlated and non-correlated subqueries
- Apply EXISTS, IN, ANY and ALL
- Solve interview questions
- Implement business-oriented SQL solutions
