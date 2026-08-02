# SQL Basics

## 📖 What is SQL?

Structured Query Language (SQL) is a standard language used to communicate with relational databases. It is used to store, retrieve, manipulate, and analyze data.

---

## 🎯 Why SQL?

SQL allows us to:

- Retrieve data from databases
- Filter required information
- Aggregate business data
- Join multiple tables
- Create reports and dashboards
- Perform ETL operations
- Support business decision-making

---

## 📚 Core SQL Commands

### DDL (Data Definition Language)

Used to define database objects.

- CREATE
- ALTER
- DROP
- TRUNCATE

---

### DML (Data Manipulation Language)

Used to manipulate data.

- INSERT
- UPDATE
- DELETE

---

### DQL (Data Query Language)

Used to retrieve data.

- SELECT

---

### DCL (Data Control Language)

Used to control permissions.

- GRANT
- REVOKE

---

### TCL (Transaction Control Language)

Used to manage transactions.

- COMMIT
- ROLLBACK
- SAVEPOINT

---

# Basic SQL Syntax

```sql
SELECT column_name
FROM table_name
WHERE condition
ORDER BY column_name;
```

---

# Example

```sql
SELECT Customer_Name,
       Account_Balance
FROM Customers
WHERE Account_Balance > 50000
ORDER BY Account_Balance DESC;
```

---

# SQL Query Execution Order

1. FROM
2. WHERE
3. GROUP BY
4. HAVING
5. WINDOW FUNCTIONS
6. SELECT
7. DISTINCT
8. ORDER BY
9. LIMIT / TOP

---

# Business Example

## Scenario

The bank wants to identify customers whose account balance is greater than ₹50,000.

### Solution

```sql
SELECT Customer_Name,
       Account_Balance
FROM Customers
WHERE Account_Balance > 50000;
```

---

# Best Practices

✅ Avoid `SELECT *`

✅ Retrieve only required columns

✅ Apply filtering using WHERE

✅ Use meaningful aliases

✅ Format SQL for readability

---

# Learning Outcome

- Understanding SQL fundamentals
- Writing basic SELECT queries
- Applying filtering using WHERE
- Sorting data using ORDER BY
- Understanding SQL command categories
