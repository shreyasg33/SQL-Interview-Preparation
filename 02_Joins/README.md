# SQL Joins

## 📖 What is a JOIN?

A JOIN is used to combine data from two or more tables based on a common column.

In real-world databases, information is often split across multiple tables to reduce redundancy and improve data integrity.

---

# Why do we use JOINs?

Instead of storing duplicate information in one table, databases normalize data into multiple tables.

JOINs allow us to retrieve meaningful information by combining those tables.

---

# Types of JOINs

## 1️⃣ INNER JOIN

Returns only matching rows from both tables.

```sql
SELECT *
FROM Customers c
INNER JOIN Accounts a
ON c.Customer_ID = a.Customer_ID;
```

### Example

Customers

| Customer_ID | Name |
|--------------|------|
| 1 | Rahul |
| 2 | Priya |
| 3 | John |

Accounts

| Customer_ID | Balance |
|--------------|----------|
| 1 | 10000 |
| 3 | 25000 |

Result

| Name | Balance |
|------|---------|
| Rahul |10000 |
| John |25000 |

---

## Business Use Case

Retrieve customers who have opened bank accounts.

---

## 2️⃣ LEFT JOIN

Returns every row from the LEFT table and matching rows from the RIGHT table.

If no match exists,

NULL is returned.

```sql
SELECT *
FROM Customers c
LEFT JOIN Accounts a
ON c.Customer_ID=a.Customer_ID;
```

Business Example

Show all customers even if they haven't opened an account.

---

## 3️⃣ RIGHT JOIN

Returns every row from RIGHT table.

---

## Business Example

Show all accounts even if customer information is missing.

---

## 4️⃣ FULL OUTER JOIN

Returns

- Matching rows

- Left only

- Right only

---

Business Example

Find mismatched customer and account records.

---

## 5️⃣ CROSS JOIN

Returns every possible combination.

Rows = Table A × Table B

---

Business Example

Generate every product-offer combination.

---

# JOIN Comparison

| JOIN | Returns |
|------|----------|
| INNER | Matching rows only |
| LEFT | All Left + Matches |
| RIGHT | All Right + Matches |
| FULL | Everything |
| CROSS | Every Combination |

---

# Best Practices

✅ Join only required tables

✅ Use meaningful aliases

✅ Join on indexed columns

✅ Filter as early as possible

❌ Avoid unnecessary joins

---

# Business Scenario

A bank wants to identify customers who have not yet opened an account.

Solution

```sql
SELECT c.Customer_Name
FROM Customers c
LEFT JOIN Accounts a
ON c.Customer_ID=a.Customer_ID
WHERE a.Customer_ID IS NULL;
```

---

# Learning Outcome

- Understanding SQL Joins

- Difference between JOIN types

- Business use cases

- Interview preparation
