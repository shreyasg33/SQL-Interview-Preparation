# SQL Views

## 📖 What is a View?

A View is a virtual table created using a SQL query. Unlike a physical table, a View does not store data. Instead, it stores only the SQL query and retrieves the latest data from the underlying tables whenever it is executed.

Think of a View as a **saved SELECT query**.

---

# 🎯 Why do Businesses use Views?

Businesses use Views to:

- Simplify complex SQL queries
- Restrict access to sensitive data
- Present only required columns
- Build reusable reporting layers
- Provide always up-to-date information

---

# Syntax

```sql
CREATE VIEW View_Name AS
SELECT ...
FROM Table_Name;
```

---

# Example

```sql
CREATE VIEW High_Value_Customers AS

SELECT Customer_ID,
       Customer_Name,
       Account_Balance
FROM Customers
WHERE Account_Balance > 50000;
```

Retrieve data

```sql
SELECT *
FROM High_Value_Customers;
```

---

# Banking Business Scenario

A bank manager wants to see only premium customers every day.

Instead of writing the same query repeatedly, create a View.

Every time the View is queried, it retrieves the latest premium customer information.

---

# Characteristics of Views

✅ Stores SQL query

✅ Does NOT store data

✅ Always returns latest data

✅ Simplifies reporting

---

# Types of Views

## Simple View

Created using a single table.

Example

```sql
CREATE VIEW Customer_Details AS

SELECT Customer_ID,
       Customer_Name
FROM Customers;
```

---

## Complex View

Created using

- Multiple Tables
- JOIN
- GROUP BY
- Aggregate Functions

Example

```sql
CREATE VIEW Branch_Summary AS

SELECT Branch_ID,
       COUNT(Customer_ID) Total_Customers
FROM Customers
GROUP BY Branch_ID;
```

---

# View vs Table

| View | Table |
|------|--------|
| Virtual | Physical |
| Stores Query | Stores Data |
| Always Latest Data | Static until updated |
| Less Storage | Consumes Storage |

---

# View vs CTAS

| View | CTAS |
|------|------|
| Stores Query | Stores Data |
| Latest Data | Snapshot |
| No Storage | Physical Storage |
| Query executes every time | Query executes once |

---

# View vs Temporary Table

| View | Temporary Table |
|------|-----------------|
| Permanent Database Object | Temporary Session Object |
| Stores Query | Stores Data |
| Reusable | Auto Deleted |

---

# Business Examples

## Example 1

Display today's premium customers.

```sql
SELECT *
FROM High_Value_Customers;
```

No matter when the query runs, the View always returns the latest qualifying customers.

---

## Example 2

Create a reporting layer for Power BI.

Instead of connecting Power BI to multiple joined tables, create a View and connect Power BI directly to it.

Benefits

- Cleaner queries
- Easier maintenance
- Centralized business logic

---

# Advantages

✅ Better readability

✅ Reusable queries

✅ Better security

✅ Always latest data

✅ Simplifies dashboard development

---

# Limitations

❌ Does not store data

❌ Can become slow for complex queries

❌ Query executes every time

---

# Best Practices

✅ Use Views for reporting.

✅ Keep View logic simple.

✅ Avoid nested Views whenever possible.

✅ Use meaningful names.

---

# 💡Tips

Remember

View

↓

Stores Query

↓

Latest Data

↓

No Storage

CTAS

↓

Stores Data

↓

Snapshot

↓

Physical Storage

Temporary Table

↓

Stores Temporary Data

↓

Session Scope

↓

Auto Deleted

---

