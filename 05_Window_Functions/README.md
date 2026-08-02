# SQL Window Functions

## 📖 What are Window Functions?

Window Functions perform calculations across a set of related rows while preserving every original row.

Unlike GROUP BY, Window Functions do not collapse rows into a single summary. Instead, they calculate values for each row based on a defined window of data.

Think of it as analyzing data without losing row-level details.

---

# 🎯 Why do Businesses use Window Functions?

Businesses use Window Functions to:

- Rank customers or employees
- Compare current and previous values
- Identify trends
- Calculate running totals
- Find top performers
- Generate reports without losing detailed records

---

# Window Function Syntax

```sql
Function_Name()
OVER
(
PARTITION BY column_name
ORDER BY column_name
)
```

---

# Anatomy of a Window Function

## OVER()

Defines the window of rows on which the calculation will be performed.

---

## PARTITION BY

Creates logical groups.

Similar to GROUP BY but keeps every row.

Example:

```sql
AVG(Salary)
OVER(PARTITION BY Department)
```

---

## ORDER BY

Defines the order of rows inside each partition.

Example:

```sql
ROW_NUMBER()
OVER(
PARTITION BY Department
ORDER BY Salary DESC
)
```

---

# Difference between GROUP BY and Window Functions

| GROUP BY | Window Function |
|-----------|-----------------|
| Summarizes rows | Preserves rows |
| Reduces number of rows | Keeps all rows |
| Used for aggregation | Used for analysis |
| Cannot show row-level details | Can show row-level details |

---

# Window Functions Covered

- ROW_NUMBER()
- RANK()
- DENSE_RANK()
- LAG()
- LEAD()
- FIRST_VALUE()
- LAST_VALUE()
- SUM()
- AVG()
- COUNT()
- MAX()
- MIN()

---

# 1️⃣ ROW_NUMBER()

Assigns a unique sequential number to every row.

Even duplicate values receive different numbers.

### Syntax

```sql
SELECT *,
ROW_NUMBER()
OVER(
ORDER BY Salary DESC
)
AS Row_Num
FROM Employees;
```

### Example

| Name | Salary | Row Number |
|------|---------|-----------|
| Priya |70000|1|
| David |65000|2|
| Sneha |60000|3|
| Rahul |50000|4|
| John |45000|5|

---

### Banking Business Scenario

Retrieve Top 5 customers by account balance.

```sql
SELECT *
FROM
(
SELECT Customer_Name,
       Account_Balance,
       ROW_NUMBER()
       OVER(ORDER BY Account_Balance DESC) rn
FROM Customers
)t
WHERE rn<=5;
```

---

# 2️⃣ RANK()

Assigns the same rank to tied values.

Leaves gaps after ties.

### Syntax

```sql
SELECT *,
RANK()
OVER(
ORDER BY Salary DESC
)
AS Rank_Num
FROM Employees;
```

### Example

| Salary | Rank |
|---------|------|
|90000|1|
|80000|2|
|80000|2|
|70000|4|

---

### Banking Business Scenario

Display Top 5 customers including ties.

---

# 3️⃣ DENSE_RANK()

Assigns same rank for ties.

Does NOT leave gaps.

### Syntax

```sql
SELECT *,
DENSE_RANK()
OVER(
ORDER BY Salary DESC
)
AS Dense_Rank
FROM Employees;
```

### Example

| Salary | Dense Rank |
|---------|------------|
|90000|1|
|80000|2|
|80000|2|
|70000|3|

---

### Banking Business Scenario

Reward customers with the same balance equally without skipping rank numbers.

---

# 4️⃣ LAG()

Returns data from the previous row.

### Syntax

```sql
SELECT Customer_Name,
       Balance,
       LAG(Balance)
OVER(ORDER BY Transaction_Date)
AS Previous_Balance
FROM Transactions;
```

---

### Business Scenario

Compare today's balance with yesterday's balance.

---

# 5️⃣ LEAD()

Returns data from the next row.

### Syntax

```sql
SELECT Customer_Name,
       Balance,
       LEAD(Balance)
OVER(ORDER BY Transaction_Date)
AS Next_Balance
FROM Transactions;
```

---

### Business Scenario

Predict the next transaction value.

---

# 6️⃣ FIRST_VALUE()

Returns the first value inside a partition.

Example:

Highest salary in every department.

---

# 7️⃣ LAST_VALUE()

Returns the last value inside a partition.

---

# Aggregate Window Functions

Window Functions also support:

```sql
SUM()

AVG()

COUNT()

MAX()

MIN()
```

Example

```sql
SELECT Employee_Name,
       Salary,
       AVG(Salary)
OVER(PARTITION BY Department)
AS Avg_Department_Salary
FROM Employees;
```

---

# Business Scenarios

## Running Total

```sql
SUM(Sales)
OVER(
ORDER BY Sales_Date
)
```

---

## Branch Average Balance

```sql
AVG(Account_Balance)
OVER(
PARTITION BY Branch_ID
)
```

---

## Highest Customer Balance per Branch

```sql
DENSE_RANK()
OVER(
PARTITION BY Branch_ID
ORDER BY Account_Balance DESC
)
```

---



# Best Practices

✅ Use PARTITION BY whenever logical grouping is required.

✅ Always specify ORDER BY for ranking functions.

✅ Prefer Window Functions over self joins when possible.

✅ Use aliases for readability.

---

# 💡Tips

Remember:

- GROUP BY → Summarizes
- Window Functions → Analyze

ROW_NUMBER()

- Unique numbering

RANK()

- Same rank
- Skips numbers

DENSE_RANK()

- Same rank
- No skipped numbers

LAG()

- Previous row

LEAD()

- Next row

---
