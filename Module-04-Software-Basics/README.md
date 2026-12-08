# Module 04 – Software Basics

**Platform:** TryHackMe  
**Learning Path:** Pre Security  
**Module Status:** Completed

## Overview

This module introduced the fundamentals of data representation, data encoding, programming, and database management.

Throughout the module, I explored how computers represent information using different number systems, how text is encoded using ASCII and Unicode, and how basic programs work using Python and JavaScript.

I also learned how relational databases organize information and how SQL queries retrieve and manage stored data.

## Rooms Completed

### 1. Data Representation

**Topics Covered:**
- How computers represent and process data.
- Binary number system (Base-2).
- Bits, bytes, and octets.
- Hexadecimal number system (Base-16).
- Hexadecimal to binary conversion.
- Decimal number system (Base-10).
- Binary to decimal conversion.
- Hexadecimal to decimal conversion.
- Octal number system (Base-8).
- Octal to binary and decimal conversion.
- RGB color representation using 24 bits (3 bytes).

**Practical Experience:**
- Used the TryHackMe conversion tool.
- Converted hexadecimal values into binary and decimal.
- Practised number-system conversions using the Base Converter.

### 2. Data Encoding

**Topics Covered:**
- Introduction to data encoding.
- Difference between data representation and data encoding.
- ASCII (American Standard Code for Information Interchange).
- ASCII control characters:
  - NUL
  - TAB
  - LF
  - CR
  - ESC
  - DEL
- Representing text using binary, hexadecimal, octal, and decimal.
- Limitations of ASCII for international languages.
- European encoding standards:
  - ISO-8859-1 (Latin-1)
  - ISO-8859-2 (Latin-2)
- Unicode and its importance.
- Unicode encoding formats:
  - UTF-8
  - UTF-16
  - UTF-32

**Practical Experience:**
- Explored how the text "TryHackMe" is represented at the byte level.
- Examined its binary, hexadecimal, octal, and decimal representations.
- Learned how different character encoding standards represent text.

### 3. Python: Simple Demo

**Topics Covered:**
- Introduction to Python programming.
- Variables and data storage.
- User input using `input()`.
- Displaying output using `print()`.
- Conditional statements:
  - `if`
  - `elif`
  - `else`
- Comparison operator: `!=`
- While loops.
- Counting program attempts.

**Practical Experience:**

Built and explored a simple **Guess the Number** game through three versions:

| File          | What I Explored                                    |
|---------------|----------------------------------------------------|
| `guess_v1.py` | Basic input and output.                            |
| `guess_v2.py` | Conditional statements and comparisons.            |
| `guess_v3.py` | Repeated guesses using loops and attempt counting. |

### 4. JavaScript: Simple Demo

**Topics Covered:**
- Introduction to JavaScript.
- Variables using `let` and `const`.
- Displaying information using `console.log()`.
- User input using Readline.
- Converting text into integers using `parseInt()`.
- Conditional statements using `if` and `else`.
- Generating random numbers using `Math.random()` and `Math.floor()`.
- While loops.
- Comparison and logical operators:
  - `!==`
  - `||`
- Closing the Readline interface using `rl.close()`.

**Practical Experience:**
- Explored a JavaScript number-guessing game.
- Followed how the program accepts and converts user input.
- Examined conditional statements and repeated guesses.
- Compared basic programming concepts in Python and JavaScript.

### 5. Database SQL Basics

**Topics Covered:**
- Introduction to databases.
- Purpose of SQL (Structured Query Language).
- Relational database structure.
- Tables, rows, and columns.
- Retrieving information using SQL queries.
- Filtering and sorting database records.

**Essential SQL Clauses Practised:**

| SQL Clause / Operator | Purpose                              |
|-----------------------|--------------------------------------|
| `SELECT`              | Selects columns to retrieve.         |
| `FROM`                | Specifies the database table.        |
| `WHERE`               | Filters records based on conditions. |
| `ORDER BY`            | Sorts retrieved records.             |
| `DESC`                | Sorts results in descending order.   |
| `*`                   | Selects all columns.                 |

**Practical Experience:**
- Explored the `Orders` and `Menu` tables.
- Retrieved complete table records.
- Selected specific columns.
- Filtered records using `WHERE`.
- Sorted results using `ORDER BY`.
- Practised basic SQL queries using the café example.

## Key Learning Outcomes

After completing this module, I gained an understanding of:

- How computers represent information using binary.
- Converting between binary, decimal, hexadecimal, and octal.
- How RGB colors are represented using bytes.
- How text is encoded using ASCII and Unicode.
- Differences between UTF-8, UTF-16, and UTF-32.
- Python programming fundamentals.
- JavaScript programming fundamentals.
- Variables, user input, conditions, and loops.
- Basic relational database structures.
- Writing SQL queries to retrieve, filter, and sort information.

## Tools and Technologies Explored

- TryHackMe
- Binary and Base Converter
- Python
- JavaScript
- SQL
- ASCII and Unicode

## Conclusion

Module 4 – Software Basics strengthened my understanding of how computers represent data, encode information, execute programs, and manage databases.

Through practical examples and interactive exercises, I explored fundamental concepts of Python, JavaScript, and SQL while developing a better understanding of how software works.

These concepts provide an important foundation for further learning in programming, web technologies, and cybersecurity.

**Status: Module Completed**

---

*Documented as part of my TryHackMe Pre Security learning journey.*
