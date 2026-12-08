# Room 05 – Database SQL Basics

**Platform:** TryHackMe  
**Learning Path:** Pre Security  
**Module:** Software Basics  
**Room Status:** Completed

## 1. Introduction

As information grows, storing and managing it becomes more difficult. A database provides an organized way to store information and retrieve it whenever required.

### What is a Database?

A database is an organized collection of information that allows users to store, manage, and retrieve data efficiently.

### What is SQL?

**SQL (Structured Query Language)** is a language used to communicate with relational databases and perform operations such as retrieving and managing data.

**Example:** A café can use a database to store customer orders, drink names, prices, and order times instead of maintaining scattered files.

## 2. Database Structure

A relational database organizes information using tables.

### Important Components

- **Table:** Organizes related information.
- **Row:** Represents one individual record.
- **Column:** Represents a particular type of information.

### Example: Orders Table

| id | drink  | price | time  |
|---:|--------|------:|-------|
| 1  | Coffee | 3.50  | 09:00 |
| 2  | Tea    | 2.50  | 09:15 |
| 3  | Latte  | 4.00  | 09:30 |

### Example: Menu Table

| drink  | price |
|--------|------:|
| Coffee | 3.50  |
| Tea    | 2.50  |
| Latte  | 4.00  |

Each row contains a record, while each column stores a specific type of information.

## 3. Using SQL Queries

SQL queries allow users to retrieve, filter, and sort information from database tables.

### A. SELECT

The `SELECT` statement specifies which columns should be retrieved.

```sql
SELECT drink, price FROM Orders;
```

This query retrieves only the `drink` and `price` columns.

### B. FROM

The `FROM` clause specifies the table from which information should be retrieved.

```sql
SELECT * FROM Orders;
```

The `*` symbol selects all columns from the specified table.

### C. WHERE

The `WHERE` clause filters records based on a condition.

```sql
SELECT * FROM Orders
WHERE drink = 'Coffee';
```

This query retrieves orders where the drink is Coffee.

### D. ORDER BY

The `ORDER BY` clause sorts the retrieved records based on a selected column.

**Ascending Order (Default):**

```sql
SELECT * FROM Orders
ORDER BY price;
```

**Descending Order:**

```sql
SELECT * FROM Orders
ORDER BY price DESC;
```

The `DESC` keyword sorts results from highest to lowest.

### E. Working with Different Tables

The same SQL clauses can be used with different tables.

For example, to display menu items sorted by price:

```sql
SELECT * FROM Menu
ORDER BY price;
```

### SQL Commands Summary

| SQL Clause | Purpose                               |
|------------|---------------------------------------|
| `SELECT`   | Selects the columns to retrieve.      |
| `FROM`     | Specifies the table.                  |
| `WHERE`    | Filters records based on a condition. |
| `ORDER BY` | Sorts the retrieved records.          |
| `DESC`     | Sorts results in descending order.    |
| `*`        | Selects all columns.                  |

## 4. Key Learning Outcomes

After completing this room, I learned:

- What databases are and why they are important.
- The purpose of SQL.
- How relational databases organize information.
- The difference between tables, rows, and columns.
- How to retrieve information using `SELECT`.
- How to specify a table using `FROM`.
- How to filter records using `WHERE`.
- How to sort results using `ORDER BY`.
- The difference between ascending and descending sorting.

## 5. Database Security Awareness

Databases often contain important information, making their security essential.

Unauthorized users changing or deleting records can affect the accuracy and availability of stored information.

Understanding SQL and database structure provides a foundation for learning about database security and common vulnerabilities.

## Conclusion

This room introduced the fundamentals of relational databases and SQL.

Through the café example, I learned how information is organized into tables and how SQL queries retrieve, filter, and sort stored records.

These concepts provide a foundation for understanding databases, web applications, and database security in cybersecurity.

**Status: Room Completed**

---

*Documented as part of my TryHackMe Pre Security learning journey.*
