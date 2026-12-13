# PostgreSQL Essentials — Part 2: INNER JOIN

> **আগের নোটের ধারাবাহিকতা:** PostgreSQL Essentials — Beginner to Intermediate Guide  
> **এই পর্বের বিষয়:** `INNER JOIN`, `ON`, Table Alias, Multiple JOIN, `WHERE`, `GROUP BY`, `HAVING` এবং বাস্তব Database Query  
> **ভাষা:** বাংলা  
> **লক্ষ্য:** একাধিক Table-এর মধ্যে সম্পর্ক ব্যবহার করে প্রয়োজনীয় Data একসঙ্গে বের করা শেখা।

---

## সূচিপত্র

1. [এই পর্ব শুরু করার আগে](#1-এই-পর্ব-শুরু-করার-আগে)
2. [JOIN কেন প্রয়োজন](#2-join-কেন-প্রয়োজন)
3. [INNER JOIN কী](#3-inner-join-কী)
4. [Practice Database তৈরি করা](#4-practice-database-তৈরি-করা)
5. [প্রথম INNER JOIN Query](#5-প্রথম-inner-join-query)
6. [ON Clause কীভাবে কাজ করে](#6-on-clause-কীভাবে-কাজ-করে)
7. [Table Alias ব্যবহার](#7-table-alias-ব্যবহার)
8. [একটি Parent Row-এর একাধিক Matching Child Row](#8-একটি-parent-row-এর-একাধিক-matching-child-row)
9. [INNER JOIN-এর সঙ্গে WHERE](#9-inner-join-এর-সঙ্গে-where)
10. [INNER JOIN-এর সঙ্গে ORDER BY, LIMIT এবং OFFSET](#10-inner-join-এর-সঙ্গে-order-by-limit-এবং-offset)
11. [INNER JOIN-এর সঙ্গে Aggregate Functions ও GROUP BY](#11-inner-join-এর-সঙ্গে-aggregate-functions-ও-group-by)
12. [HAVING দিয়ে Group Filter](#12-having-দিয়ে-group-filter)
13. [একাধিক Table-এর সঙ্গে INNER JOIN](#13-একাধিক-table-এর-সঙ্গে-inner-join)
14. [Many-to-Many Relationship ও Junction Table](#14-many-to-many-relationship-ও-junction-table)
15. [INNER JOIN এবং LEFT JOIN-এর পার্থক্য](#15-inner-join-এবং-left-join-এর-পার্থক্য)
16. [INNER JOIN এবং NULL](#16-inner-join-এবং-null)
17. [JOIN বনাম Subquery](#17-join-বনাম-subquery)
18. [SQL Logical Processing Order](#18-sql-logical-processing-order)
19. [Common Mistakes](#19-common-mistakes)
20. [Performance ও Index-এর ধারণা](#20-performance-ও-index-এর-ধারণা)
21. [দ্রুত Revision Cheat Sheet](#21-দ্রুত-revision-cheat-sheet)
22. [Practice Assignment](#22-practice-assignment)
23. [Assignment Solutions — নিজে চেষ্টা করার পর দেখবে](#23-assignment-solutions--নিজে-চেষ্টা-করার-পর-দেখবে)

---

# 1. এই পর্ব শুরু করার আগে

এই নোটটি আগের PostgreSQL Essentials README-এর পরের অংশ। আগের পর্বে তুমি শিখেছ:

- `NULL` এবং `COALESCE()`
- `LIMIT`, `OFFSET` ও Pagination
- `UPDATE` এবং `RETURNING`
- `DELETE`, `TRUNCATE`, `DROP` ও Soft Delete
- Aggregate Functions এবং `GROUP BY`
- Primary Key, Foreign Key ও Database Relationships

এই পর্ব বুঝতে বিশেষভাবে নিচের বিষয়গুলো জানা দরকার:

- `SELECT`, `FROM`, `WHERE`
- Primary Key এবং Foreign Key
- One-to-Many ও Many-to-Many Relationship
- `COUNT()`, `AVG()`, `SUM()`
- `GROUP BY`, `HAVING` এবং `ORDER BY`

**এই পর্বের মূল লক্ষ্য:** আলাদা আলাদা Table-এ রাখা সম্পর্কিত Data কীভাবে এক Query-তে একসঙ্গে আনা যায়, সেটি শেখা।

---

# 2. JOIN কেন প্রয়োজন

বাস্তব Database-এ সাধারণত সব তথ্য একটি Table-এ রাখা হয় না। একই তথ্য বারবার সংরক্ষণ না করে আলাদা Table-এ রাখা হয় এবং Primary Key ও Foreign Key দিয়ে তাদের মধ্যে সম্পর্ক তৈরি করা হয়।

ধরো, একটি University Database-এ দুইটি Table রয়েছে:

### `departments`

| id | department_name |
|---:|---|
| 1 | CSE |
| 2 | EEE |
| 3 | BBA |
| 4 | English |

### `students`

| id | name | department_id |
|---:|---|---:|
| 1 | Rahim | 1 |
| 2 | Karim | 2 |
| 3 | Sakib | 1 |
| 4 | Nadia | 3 |
| 5 | Hasan | 1 |
| 6 | Imran | NULL |

`students` Table-এ Department-এর নাম সরাসরি রাখা হয়নি। সেখানে শুধু `department_id` রাখা হয়েছে।

এখন `students` থেকে শুধু Query চালালে Student-এর নাম এবং Department ID পাওয়া যাবে, কিন্তু Department-এর নাম পাওয়া যাবে না। আবার `departments` Table থেকে Query চালালে Department-এর নাম পাওয়া যাবে, কিন্তু কোন Student সেখানে পড়ে তা পাওয়া যাবে না।

দুই Table-এর সম্পর্কিত তথ্য একসঙ্গে পেতে JOIN ব্যবহার করা হয়।

## JOIN-এর প্রধান ধরন

| JOIN | সাধারণ কাজ |
|---|---|
| `INNER JOIN` | দুই Table-এর Matching Row দেখায় |
| `LEFT JOIN` | বাম Table-এর সব Row এবং ডান Table-এর Matching Row দেখায় |
| `RIGHT JOIN` | ডান Table-এর সব Row এবং বাম Table-এর Matching Row দেখায় |
| `FULL OUTER JOIN` | দুই Table-এর সব Row রাখে; Match না পেলে অন্য পাশ NULL হয় |
| `CROSS JOIN` | দুই Table-এর প্রতিটি Row-এর সঙ্গে অন্য Table-এর প্রতিটি Row-এর Combination তৈরি করে |

এই পর্বে আমরা মূলত `INNER JOIN` শিখব।

---

# 3. INNER JOIN কী

`INNER JOIN` হলো SQL-এর একটি JOIN Operation, যা নির্দিষ্ট Join Condition অনুযায়ী দুই Table-এর মধ্যে Matching Row-গুলো Return করে। কোনো Row-এর জন্য Match না পাওয়া গেলে সেই Row INNER JOIN-এর Result-এ আসে না।

সহজভাবে:

> দুই Table-এর মধ্যে যেসব Row-এর সম্পর্ক নির্ধারিত Condition অনুযায়ী মিলে যায়, INNER JOIN শুধু সেগুলো দেখায়।

আমাদের উদাহরণে:

- Rahim-এর `department_id = 1`; Department ID 1 হলো CSE। তাই Rahim এবং CSE Match করবে।
- Karim-এর `department_id = 2`; Department ID 2 হলো EEE। তাই Karim এবং EEE Match করবে।
- Imran-এর `department_id = NULL`; কোনো Department ID-এর সঙ্গে Match পাওয়া যাবে না। তাই Imran INNER JOIN Result-এ আসবে না।
- English Department-এর কোনো Student নেই। তাই English-ও INNER JOIN Result-এ আসবে না।

## INNER JOIN-এর Syntax

```sql
SELECT
    table_1.column_name,
    table_2.column_name
FROM table_1
INNER JOIN table_2
    ON table_1.matching_column = table_2.matching_column;
```

এখানে:

| অংশ | কাজ |
|---|---|
| `SELECT` | কোন Column-এর তথ্য দেখতে চাই তা নির্ধারণ করে |
| `FROM` | মূল Table নির্ধারণ করে |
| `INNER JOIN` | দ্বিতীয় Table যুক্ত করে |
| `ON` | কোন Condition অনুযায়ী Row Match হবে তা নির্ধারণ করে |

**নোট:** PostgreSQL-এ শুধু `JOIN` লিখলেও সাধারণত `INNER JOIN` বোঝায়। স্পষ্টতার জন্য শেখার সময় `INNER JOIN` লেখা ভালো।

---

# 4. Practice Database তৈরি করা

নিচের SQL একটি ছোট University Database তৈরি করে। উদাহরণগুলো একই Database-এ পরীক্ষা করতে পারবে। যদি তোমার Database-এ একই নামে Table আগে থেকেই থাকে, তাহলে আলাদা Practice Database ব্যবহার করো অথবা নামগুলো নিজের মতো পরিবর্তন করো।

## 4.1 Parent Table: departments

```sql
CREATE TABLE departments (
    id SERIAL PRIMARY KEY,
    department_name VARCHAR(100) NOT NULL UNIQUE
);
```

## 4.2 Child Table: students

```sql
CREATE TABLE students (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    age INT,
    marks NUMERIC(5, 2),
    department_id INT,

    CONSTRAINT fk_students_department
        FOREIGN KEY (department_id)
        REFERENCES departments(id)
);
```

এখানে:

- `departments.id` হলো Primary Key।
- `students.department_id` হলো Foreign Key।
- Student-এর Department ID অবশ্যই Parent Table-এর কোনো ID হতে হবে; তবে Column-টি NULL গ্রহণ করতে পারে।

## 4.3 Department Data Insert

```sql
INSERT INTO departments (department_name)
VALUES
    ('CSE'),
    ('EEE'),
    ('BBA'),
    ('English');
```

## 4.4 Student Data Insert

```sql
INSERT INTO students (name, age, marks, department_id)
VALUES
    ('Rahim', 22, 85, 1),
    ('Karim', 23, 90, 2),
    ('Sakib', 21, 75, 1),
    ('Nadia', 24, 95, 3),
    ('Hasan', 22, 80, 1),
    ('Imran', 21, 78, NULL);
```

এখন Table দুটোতে নিচের Data থাকবে:

### departments

| id | department_name |
|---:|---|
| 1 | CSE |
| 2 | EEE |
| 3 | BBA |
| 4 | English |

### students

| id | name | age | marks | department_id |
|---:|---|---:|---:|---:|
| 1 | Rahim | 22 | 85 | 1 |
| 2 | Karim | 23 | 90 | 2 |
| 3 | Sakib | 21 | 75 | 1 |
| 4 | Nadia | 24 | 95 | 3 |
| 5 | Hasan | 22 | 80 | 1 |
| 6 | Imran | 21 | 78 | NULL |

---

# 5. প্রথম INNER JOIN Query

আমরা চাই Student-এর নাম এবং তার Department-এর নাম একসঙ্গে দেখতে।

```sql
SELECT
    students.name,
    departments.department_name
FROM students
INNER JOIN departments
    ON students.department_id = departments.id;
```

### Result

| name | department_name |
|---|---|
| Rahim | CSE |
| Karim | EEE |
| Sakib | CSE |
| Nadia | BBA |
| Hasan | CSE |

### Query কীভাবে কাজ করেছে?

1. `FROM students` দিয়ে Student Table থেকে শুরু করেছে।
2. `INNER JOIN departments` দিয়ে Department Table যুক্ত করেছে।
3. `ON students.department_id = departments.id` দিয়ে দুই Table-এর মধ্যে Match খুঁজেছে।
4. শুধু Matching Row-এর Student Name ও Department Name Return করেছে।

Imran-এর Department ID NULL হওয়ায় তার Match হয়নি। English Department-এর কোনো Student না থাকায় সেটিও Result-এ আসেনি।

**মনে রাখবে:** INNER JOIN কোনো Table-এর Data Delete বা Update করে না। এটি শুধু Query Result তৈরি করে।

---

# 6. ON Clause কীভাবে কাজ করে

`ON` নির্ধারণ করে দুই Table-এর কোন Column-এর Value মিলিয়ে Row Match করা হবে।

আমাদের Query-তে:

```sql
ON students.department_id = departments.id
```

এর অর্থ:

- প্রথমে Student-এর `department_id` দেখা হবে।
- এরপর Department Table-এর `id`-এর সঙ্গে তুলনা করা হবে।
- দুই Value সমান হলে সংশ্লিষ্ট Row Match করবে।

উদাহরণ:

```text
Rahim.department_id = 1
CSE.id               = 1

1 = 1  -> Match
```

তাই Result-এ পাওয়া যাবে:

```text
Rahim | CSE
```

## ভুল Join Condition-এর উদাহরণ

```sql
-- এই উদাহরণে ভুল Column দিয়ে Match করা হয়েছে
SELECT
    s.name,
    d.department_name
FROM students AS s
INNER JOIN departments AS d
    ON s.id = d.id;
```

এখানে Student-এর নিজের ID-এর সঙ্গে Department-এর ID মিলানো হচ্ছে। কিন্তু আমাদের প্রয়োজন Student-এর `department_id`-এর সঙ্গে Department-এর `id` মিলানো।

সঠিক:

```sql
ON s.department_id = d.id
```

**মনে রাখবে:** একই নামের Column হলেই যে সেগুলো Join Key হবে, তা নয়। Database Relationship বুঝে সঠিক Column নির্বাচন করতে হবে।

---

# 7. Table Alias ব্যবহার

বড় Query-তে বারবার Table-এর সম্পূর্ণ নাম লিখলে Query পড়া কঠিন হতে পারে। Table Alias ব্যবহার করে সংক্ষিপ্ত নাম দেওয়া যায়।

```sql
SELECT
    s.name,
    d.department_name
FROM students AS s
INNER JOIN departments AS d
    ON s.department_id = d.id;
```

এখানে:

| Alias | আসল Table |
|---|---|
| `s` | `students` |
| `d` | `departments` |

তাই:

- `s.name` মানে `students.name`।
- `d.department_name` মানে `departments.department_name`।
- `s.department_id = d.id` হলো Join Condition।

`AS` বাদ দিয়েও Alias লেখা যায়:

```sql
FROM students s
INNER JOIN departments d
    ON s.department_id = d.id;
```

দুই Query একইভাবে কাজ করবে।

## Column Alias

Result-এর Column-এর নাম আরও পরিষ্কার করতে `AS` ব্যবহার করা যায়:

```sql
SELECT
    s.name AS student_name,
    d.department_name AS department
FROM students s
INNER JOIN departments d
    ON s.department_id = d.id;
```

Alias মূল Table বা Column-এর নাম পরিবর্তন করে না; এটি শুধু Query-এর ওই অংশে সাময়িক নাম দেয়।

---

# 8. একটি Parent Row-এর একাধিক Matching Child Row

একটি Department-এর অধীনে একাধিক Student থাকতে পারে। তাই একই Department Name Result-এ একাধিকবার আসা স্বাভাবিক।

উদাহরণ:

| student_name | department |
|---|---|
| Rahim | CSE |
| Sakib | CSE |
| Hasan | CSE |
| Karim | EEE |

CSE তিনবার এসেছে, কারণ তিনজন Student CSE Department-এর অধীনে আছে। এটি Duplicate বা ভুল Result নয়; প্রতিটি Student-এর জন্য আলাদা Result Row।

## শুধু Department-এর Unique নাম চাইলে

```sql
SELECT DISTINCT
    d.department_name
FROM students s
INNER JOIN departments d
    ON s.department_id = d.id;
```

`DISTINCT` একই Department Name বারবার এলে একবার করে দেখাবে। তবে এটি Student-ভিত্তিক বিস্তারিত Result-এর পরিবর্তে Unique Department List তৈরি করে।

---

# 9. INNER JOIN-এর সঙ্গে WHERE

JOIN দিয়ে সম্পর্কিত Data আনার পর `WHERE` ব্যবহার করে নির্দিষ্ট Row Filter করা যায়।

## শুধু CSE Student

```sql
SELECT
    s.name,
    d.department_name
FROM students s
INNER JOIN departments d
    ON s.department_id = d.id
WHERE d.department_name = 'CSE';
```

Result:

| name | department_name |
|---|---|
| Rahim | CSE |
| Sakib | CSE |
| Hasan | CSE |

## বয়স ২২ বা তার বেশি এমন Student

```sql
SELECT
    s.name,
    s.age,
    d.department_name
FROM students s
INNER JOIN departments d
    ON s.department_id = d.id
WHERE s.age >= 22;
```

## একাধিক Condition

শুধু CSE Department এবং Marks ৮০ বা তার বেশি এমন Student:

```sql
SELECT
    s.name,
    s.marks,
    d.department_name
FROM students s
INNER JOIN departments d
    ON s.department_id = d.id
WHERE d.department_name = 'CSE'
  AND s.marks >= 80;
```

এখানে JOIN প্রথমে Table-এর সম্পর্কিত Row তৈরি করে; WHERE শর্ত অনুযায়ী প্রয়োজনীয় Row Filter করে।

---

# 10. INNER JOIN-এর সঙ্গে ORDER BY, LIMIT এবং OFFSET

JOIN Result-ও `ORDER BY`, `LIMIT` ও `OFFSET` দিয়ে সাজানো এবং Page আকারে দেখানো যায়।

## বয়স অনুযায়ী বড় থেকে ছোট সাজানো

```sql
SELECT
    s.id,
    s.name,
    s.age,
    d.department_name
FROM students s
INNER JOIN departments d
    ON s.department_id = d.id
ORDER BY s.age DESC, s.id ASC;
```

এখানে `s.id ASC` অতিরিক্ত Sort Key হিসেবে ব্যবহার করা হয়েছে। একই বয়সের Student থাকলে তাদের ক্রম স্থিতিশীল রাখতে এটি সাহায্য করে।

## সবচেয়ে বেশি বয়সী ৩ জন

```sql
SELECT
    s.name,
    s.age,
    d.department_name
FROM students s
INNER JOIN departments d
    ON s.department_id = d.id
ORDER BY s.age DESC, s.id ASC
LIMIT 3;
```

## Pagination: প্রতি Page-এ ২ জন

Page 1:

```sql
SELECT s.name, d.department_name
FROM students s
INNER JOIN departments d
    ON s.department_id = d.id
ORDER BY s.id
LIMIT 2 OFFSET 0;
```

Page 2:

```sql
SELECT s.name, d.department_name
FROM students s
INNER JOIN departments d
    ON s.department_id = d.id
ORDER BY s.id
LIMIT 2 OFFSET 2;
```

সাধারণ Formula:

```text
OFFSET = (page - 1) * limit
```

Pagination-এ `ORDER BY` ব্যবহার করা জরুরি। নির্দিষ্ট Sort Order না থাকলে কোন Row আগে বা পরে আসবে তা নিশ্চিত নয়।

---

# 11. INNER JOIN-এর সঙ্গে Aggregate Functions ও GROUP BY

আগের পর্বে তুমি `COUNT()`, `SUM()`, `AVG()`, `MAX()`, `MIN()` এবং `GROUP BY` শিখেছ। এগুলো JOIN-এর সঙ্গে ব্যবহার করলে বাস্তব Report তৈরি করা যায়।

## প্রতিটি Department-এ কতজন Student

```sql
SELECT
    d.department_name,
    COUNT(s.id) AS total_students
FROM departments d
INNER JOIN students s
    ON d.id = s.department_id
GROUP BY d.id, d.department_name;
```

Result:

| department_name | total_students |
|---|---:|
| CSE | 3 |
| EEE | 1 |
| BBA | 1 |

English Department আসেনি, কারণ INNER JOIN-এ কোনো Matching Student পাওয়া যায়নি।

## প্রতিটি Department-এর Average Marks

```sql
SELECT
    d.department_name,
    ROUND(AVG(s.marks), 2) AS average_marks
FROM departments d
INNER JOIN students s
    ON d.id = s.department_id
GROUP BY d.id, d.department_name
ORDER BY average_marks DESC;
```

## একাধিক Aggregate Function

```sql
SELECT
    d.department_name,
    COUNT(s.id) AS total_students,
    SUM(s.marks) AS total_marks,
    ROUND(AVG(s.marks), 2) AS average_marks,
    MAX(s.marks) AS highest_marks,
    MIN(s.marks) AS lowest_marks
FROM departments d
INNER JOIN students s
    ON d.id = s.department_id
GROUP BY d.id, d.department_name
ORDER BY average_marks DESC;
```

এটি একটি Department Performance Report তৈরি করে।

**কেন `COUNT(s.id)` ব্যবহার করা হয়েছে?** `s.id` Student Table-এর Primary Key, তাই Matching Student থাকলে সেটি NULL হবে না। এই Query-তে INNER JOIN ব্যবহার করায় `COUNT(*)`-ও একই সংখ্যার Row গণনা করত। তবে LEFT JOIN-এ পার্থক্য গুরুত্বপূর্ণ; পরের অংশে তা ব্যাখ্যা করা হয়েছে।

---

# 12. HAVING দিয়ে Group Filter

`WHERE` Row Filter করে, আর `HAVING` Group তৈরি হওয়ার পর Aggregate Result-এর ভিত্তিতে Group Filter করে।

ধরো, শুধু যেসব Department-এ ২ জনের বেশি Student রয়েছে সেগুলো দেখতে চাও:

```sql
SELECT
    d.department_name,
    COUNT(s.id) AS total_students
FROM departments d
INNER JOIN students s
    ON d.id = s.department_id
GROUP BY d.id, d.department_name
HAVING COUNT(s.id) > 2;
```

শুধু যেসব Department-এর Average Marks ৮০-এর বেশি:

```sql
SELECT
    d.department_name,
    ROUND(AVG(s.marks), 2) AS average_marks
FROM departments d
INNER JOIN students s
    ON d.id = s.department_id
GROUP BY d.id, d.department_name
HAVING AVG(s.marks) > 80;
```

## WHERE এবং HAVING একসঙ্গে

শুধু CSE ও EEE Department-এর Student নিয়ে Group তৈরি করব, এরপর যেসব Department-এ কমপক্ষে ২ জন Student আছে সেগুলো দেখব:

```sql
SELECT
    d.department_name,
    COUNT(s.id) AS total_students
FROM departments d
INNER JOIN students s
    ON d.id = s.department_id
WHERE d.department_name IN ('CSE', 'EEE')
GROUP BY d.id, d.department_name
HAVING COUNT(s.id) >= 2;
```

| Clause | কাজ |
|---|---|
| `WHERE` | Group তৈরির আগে Row Filter |
| `GROUP BY` | Row-গুলোকে Group করা |
| `HAVING` | Group তৈরির পরে Group Filter |

---

# 13. একাধিক Table-এর সঙ্গে INNER JOIN

বাস্তব Application-এ তিনটি বা তার বেশি Table JOIN করতে হয়। প্রতিটি JOIN-এর জন্য সঠিক Relationship Condition দিতে হবে।

এবার Online Bookstore-এর উদাহরণ দেখি।

## 13.1 Sample Schema

```sql
CREATE TABLE customers (
    customer_id SERIAL PRIMARY KEY,
    first_name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE NOT NULL
);

CREATE TABLE books (
    book_id SERIAL PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    price NUMERIC(10, 2) NOT NULL
);

CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    customer_id INT NOT NULL REFERENCES customers(customer_id),
    book_id INT NOT NULL REFERENCES books(book_id),
    order_date DATE DEFAULT CURRENT_DATE,
    quantity INT NOT NULL CHECK (quantity > 0),
    total_amount NUMERIC(10, 2) NOT NULL CHECK (total_amount >= 0)
);
```

এই উদাহরণে `orders` Table-এর একটি Row একটি Book-এর Order নির্দেশ করে। বাস্তব কোনো Order-এ একাধিক Book থাকতে পারে—সেই Design-এর জন্য আলাদা `order_items` Table প্রয়োজন হতে পারে।

## 13.2 Sample Data

```sql
INSERT INTO customers (first_name, email)
VALUES
    ('Rahim', 'rahim@example.com'),
    ('Karim', 'karim@example.com'),
    ('Nadia', 'nadia@example.com');

INSERT INTO books (title, price)
VALUES
    ('The Great Gatsby', 12.99),
    ('1984', 19.99),
    ('The Alchemist', 13.99);

INSERT INTO orders (customer_id, book_id, order_date, quantity, total_amount)
VALUES
    (1, 1, '2025-05-10', 2, 25.98),
    (1, 2, '2025-05-15', 1, 19.99),
    (2, 3, '2025-05-20', 3, 41.97),
    (3, 1, '2025-05-21', 1, 12.99);
```

## 13.3 Customer, Order এবং Book একসঙ্গে দেখা

```sql
SELECT
    c.first_name AS customer_name,
    b.title AS book_title,
    o.order_id,
    o.quantity,
    o.total_amount,
    o.order_date
FROM customers c
INNER JOIN orders o
    ON c.customer_id = o.customer_id
INNER JOIN books b
    ON o.book_id = b.book_id
ORDER BY o.order_id;
```

Result:

| customer_name | book_title | order_id | quantity | total_amount |
|---|---|---:|---:|---:|
| Rahim | The Great Gatsby | 1 | 2 | 25.98 |
| Rahim | 1984 | 2 | 1 | 19.99 |
| Karim | The Alchemist | 3 | 3 | 41.97 |
| Nadia | The Great Gatsby | 4 | 1 | 12.99 |

### Query কীভাবে কাজ করেছে?

1. `customers c` মূল Table হিসেবে নেওয়া হয়েছে।
2. প্রথম JOIN-এ Customer ID দিয়ে Orders যুক্ত হয়েছে।
3. দ্বিতীয় JOIN-এ Book ID দিয়ে Books যুক্ত হয়েছে।
4. `SELECT` তিনটি Table থেকে প্রয়োজনীয় Column নিয়েছে।
5. `ORDER BY` Order ID অনুযায়ী Result সাজিয়েছে।

**মনে রাখবে:** প্রতিটি JOIN-এর `ON` Condition সঠিক হতে হবে। ভুল Condition দিলে অপ্রত্যাশিত বা অতিরিক্ত Row তৈরি হতে পারে।

---

# 14. Many-to-Many Relationship ও Junction Table

একটি Student একাধিক Course-এ Enroll করতে পারে এবং একটি Course-এ একাধিক Student থাকতে পারে। এটি Many-to-Many Relationship।

এই সম্পর্ক বাস্তবায়নের জন্য Junction Table ব্যবহার করা হয়।

## 14.1 Tables তৈরি

```sql
CREATE TABLE courses (
    id SERIAL PRIMARY KEY,
    course_name VARCHAR(100) NOT NULL
);

CREATE TABLE enrollments (
    student_id INT NOT NULL REFERENCES students(id),
    course_id INT NOT NULL REFERENCES courses(id),
    enrolled_at DATE DEFAULT CURRENT_DATE,

    PRIMARY KEY (student_id, course_id)
);
```

এখানে:

- `enrollments.student_id` → `students.id` Reference করে।
- `enrollments.course_id` → `courses.id` Reference করে।
- Composite Primary Key একই Student-এর একই Course-এ Duplicate Enrollment আটকায়।

## 14.2 Sample Data

```sql
INSERT INTO courses (course_name)
VALUES
    ('Database Fundamentals'),
    ('Backend Development'),
    ('TypeScript');

INSERT INTO enrollments (student_id, course_id)
VALUES
    (1, 1),
    (1, 2),
    (2, 1),
    (3, 1),
    (3, 3),
    (4, 2);
```

উপরের Student ID-গুলো আগের Sample Data-এর সঙ্গে সম্পর্কিত।

## 14.3 Student কোন Course-এ Enroll করেছে?

```sql
SELECT
    s.name AS student_name,
    c.course_name,
    e.enrolled_at
FROM enrollments e
INNER JOIN students s
    ON e.student_id = s.id
INNER JOIN courses c
    ON e.course_id = c.id
ORDER BY s.id, c.id;
```

এখানে তিনটি Table যুক্ত হয়েছে:

- `enrollments` হলো Junction Table।
- `students` থেকে Student-এর নাম পাওয়া হয়েছে।
- `courses` থেকে Course-এর নাম পাওয়া হয়েছে।

এই Pattern Course Management, Event Booking, E-commerce এবং অন্যান্য Many-to-Many Database-এ কাজে লাগে।

---

# 15. INNER JOIN এবং LEFT JOIN-এর পার্থক্য

এই দুটি JOIN-এর পার্থক্য বোঝা জরুরি।

ধরো, `departments` Table-এ CSE, EEE, BBA এবং English আছে। কিন্তু English Department-এর কোনো Student নেই।

## INNER JOIN

```sql
SELECT
    d.department_name,
    s.name
FROM departments d
INNER JOIN students s
    ON d.id = s.department_id;
```

শুধু যেসব Department-এর Student আছে, সেগুলো দেখাবে।

## LEFT JOIN

```sql
SELECT
    d.department_name,
    s.name
FROM departments d
LEFT JOIN students s
    ON d.id = s.department_id;
```

এখানে সব Department দেখাবে। English-এর কোনো Student নেই বলে `s.name` হবে NULL।

| বিষয় | INNER JOIN | LEFT JOIN |
|---|---|---|
| Matching Row | দেখায় | দেখায় |
| বাম Table-এর Unmatched Row | বাদ দেয় | রাখে |
| ডান Table-এর Unmatched Row | বাদ দেয় | NULL দেখায় |
| সাধারণ ব্যবহার | শুধু সম্পর্কিত Record দরকার | বাম Table-এর সব Record দরকার |

### বাস্তব উদাহরণ

- শুধু Order করা Customer চাইলে: `INNER JOIN`।
- Order করুক বা না করুক সব Customer চাইলে: `LEFT JOIN`।
- শুধু Enrolled Student-এর Course চাইলে: `INNER JOIN`।
- সব Student এবং থাকলে তাদের Course চাইলে: `LEFT JOIN`।

---

# 16. INNER JOIN এবং NULL

আগের পর্বে তুমি NULL শিখেছ। JOIN-এর ক্ষেত্রেও এর আচরণ জানা প্রয়োজন।

আমাদের `students` Table-এ Imran-এর `department_id` NULL:

| name | department_id |
|---|---:|
| Rahim | 1 |
| Karim | 2 |
| Imran | NULL |

এই Condition:

```sql
ON s.department_id = d.id
```

Imran-এর জন্য কোনো Match তৈরি করবে না। কারণ SQL-এ NULL সাধারণ Equality দিয়ে অন্য Value-এর সমান হয় না। তাই Imran INNER JOIN Result-এ আসবে না।

যদি Student-কে বাদ না দিয়ে Department না থাকলেও দেখাতে চাও, তাহলে `LEFT JOIN` ব্যবহার করবে:

```sql
SELECT
    s.name,
    COALESCE(d.department_name, 'No Department') AS department
FROM students s
LEFT JOIN departments d
    ON s.department_id = d.id;
```

এখানে `COALESCE()` শুধু Display Result-এ NULL-এর বদলে `No Department` দেখাচ্ছে; Database-এর মূল Foreign Key Value পরিবর্তন করছে না।

---

# 17. JOIN বনাম Subquery

কিছু কাজ JOIN এবং Subquery—দুইভাবেই করা যায়।

ধরো, শুধু CSE Department-এর Student দেখতে চাও।

## Subquery দিয়ে

```sql
SELECT *
FROM students
WHERE department_id = (
    SELECT id
    FROM departments
    WHERE department_name = 'CSE'
);
```

Subquery প্রথমে CSE-এর ID বের করে; বাইরের Query সেই ID-যুক্ত Student নির্বাচন করে।

## INNER JOIN দিয়ে

```sql
SELECT
    s.id,
    s.name,
    d.department_name
FROM students s
INNER JOIN departments d
    ON s.department_id = d.id
WHERE d.department_name = 'CSE';
```

JOIN-এর মাধ্যমে Student ও Department-এর Column একসঙ্গে পাওয়া যায়।

| JOIN | Subquery |
|---|---|
| একাধিক Table-এর Column একসঙ্গে দেখাতে সুবিধাজনক | একটি Query-এর Result অন্য Query-তে ব্যবহার করতে সুবিধাজনক |
| Table Relationship স্পষ্টভাবে দেখায় | Nested Query বা নির্দিষ্ট Filter-এ সুবিধাজনক |
| Report তৈরিতে বহুল ব্যবহৃত | `IN`, `EXISTS` ইত্যাদির সঙ্গে কার্যকর |

কোনটি দ্রুত হবে তা সবসময় এক নিয়মে বলা যায় না। Query, Index, Data এবং PostgreSQL-এর Query Planner-এর ওপর Performance নির্ভর করে।

---

# 18. SQL Logical Processing Order

একটি JOIN Query-তে কোন Clause কীভাবে কাজ করে, তা বোঝার জন্য Logical Processing Order জানা ভালো।

উদাহরণ:

```sql
SELECT
    d.department_name,
    COUNT(s.id) AS total_students
FROM departments d
INNER JOIN students s
    ON d.id = s.department_id
WHERE s.age >= 20
GROUP BY d.id, d.department_name
HAVING COUNT(s.id) >= 2
ORDER BY total_students DESC
LIMIT 5;
```

সাধারণ Logical Order:

1. `FROM` — মূল Table নির্বাচন।
2. `JOIN` / `ON` — অন্য Table যুক্ত করা এবং Matching Condition প্রয়োগ।
3. `WHERE` — Row Filter করা।
4. `GROUP BY` — Group তৈরি করা।
5. `HAVING` — Group Filter করা।
6. `SELECT` — প্রয়োজনীয় Column ও Expression তৈরি করা।
7. `DISTINCT` — Duplicate Result Row সরানো, যদি ব্যবহার করা হয়।
8. `ORDER BY` — Result Sort করা।
9. `LIMIT` / `OFFSET` — Result-এর নির্দিষ্ট অংশ নেওয়া।

এটি SQL-এর Logical Processing Order; PostgreSQL-এর বাস্তব Execution Plan অভ্যন্তরীণভাবে ভিন্নভাবে কাজ করতে পারে।

---

# 19. Common Mistakes

## Mistake 1: ভুল Column দিয়ে JOIN করা

```sql
-- ভুল Relationship
ON s.id = d.id

-- সঠিক Relationship
ON s.department_id = d.id
```

## Mistake 2: একই নামের Column নির্দিষ্ট না করা

দুই Table-তেই `id` থাকলে শুধু `id` লিখলে Ambiguous Column Error হতে পারে।

ভালো পদ্ধতি:

```sql
SELECT
    s.id AS student_id,
    d.id AS department_id,
    s.name,
    d.department_name
FROM students s
INNER JOIN departments d
    ON s.department_id = d.id;
```

## Mistake 3: Duplicate Row-কে ভুল মনে করা

One-to-Many Relationship-এ একটি Department-এর নাম অনেকবার আসা স্বাভাবিক। শুধু Unique নাম চাইলে `DISTINCT` ব্যবহার করতে পারো।

## Mistake 4: INNER JOIN দিয়ে সব Parent Row পাওয়ার আশা করা

যে Department-এর কোনো Student নেই, INNER JOIN সেটি দেখাবে না। সব Department দরকার হলে `LEFT JOIN` ব্যবহার করো।

## Mistake 5: JOIN Condition বাদ দেওয়া

সঠিক Join Condition ছাড়া দুই Table-এর প্রতিটি Row-এর সঙ্গে অন্য Table-এর প্রতিটি Row-এর Combination তৈরি হতে পারে। এতে অপ্রত্যাশিত বিশাল Result হতে পারে।

## Mistake 6: JOIN-এর পর COUNT(*) ও COUNT(child.id)-এর পার্থক্য না বোঝা

INNER JOIN-এ Matching Row ছাড়া অন্য Row থাকে না, তাই অনেক ক্ষেত্রে `COUNT(*)` ও `COUNT(child.id)` একই Result দেয়। কিন্তু LEFT JOIN-এ Unmatched Parent-এর জন্যও একটি Result Row থাকে। তখন `COUNT(*)` ১ গণনা করতে পারে, আর `COUNT(child.id)` ০ দেয়।

## Mistake 7: SELECT * ব্যবহার করে অপ্রয়োজনীয় Column আনা

বড় Query-তে `SELECT *` না লিখে প্রয়োজনীয় Column নির্দিষ্ট করো। এতে Result পরিষ্কার হয় এবং অপ্রয়োজনীয় Data কম আসে।

---

# 20. Performance ও Index-এর ধারণা

বড় Database-এ JOIN Query চালানোর সময় Performance গুরুত্বপূর্ণ।

ধরো, `students` Table-এ অনেক Row আছে এবং তুমি বারবার এই Query চালাচ্ছ:

```sql
SELECT
    s.name,
    d.department_name
FROM students s
INNER JOIN departments d
    ON s.department_id = d.id;
```

`departments.id` Primary Key হওয়ায় PostgreSQL সেখানে Unique Index রাখে। কিন্তু `students.department_id` Foreign Key Column-এ PostgreSQL স্বয়ংক্রিয়ভাবে Index তৈরি করে না।

এই Column-এ Filter বা JOIN অনেক বেশি হলে Index সহায়ক হতে পারে:

```sql
CREATE INDEX idx_students_department_id
ON students(department_id);
```

Index তৈরি করার আগে Query Pattern এবং Workload বিবেচনা করবে। অতিরিক্ত Index Insert, Update ও Delete-এর খরচ বাড়াতে পারে এবং Storage ব্যবহার করে।

## EXPLAIN দিয়ে Query Plan দেখা

```sql
EXPLAIN
SELECT
    s.name,
    d.department_name
FROM students s
INNER JOIN departments d
    ON s.department_id = d.id;
```

PostgreSQL কীভাবে Query চালানোর পরিকল্পনা করছে, তা দেখা যায়।

বাস্তব Execution Time ও Actual Row জানতে:

```sql
EXPLAIN ANALYZE
SELECT
    s.name,
    d.department_name
FROM students s
INNER JOIN departments d
    ON s.department_id = d.id;
```

`EXPLAIN ANALYZE` Query-টি সত্যিই Execute করে। তাই `SELECT`-এর ক্ষেত্রে সাধারণত নিরাপদে ব্যবহার করা যায়; কিন্তু কোনো Data পরিবর্তনকারী Query-এর সঙ্গে ব্যবহার করলে সেটি বাস্তবেই Execute হবে।

---

# 21. দ্রুত Revision Cheat Sheet

| SQL | কাজ |
|---|---|
| `INNER JOIN` | দুই Table-এর Matching Row Return |
| `ON` | Matching Condition নির্ধারণ |
| `AS` | Table বা Column Alias |
| `WHERE` | Row Filter |
| `GROUP BY` | একই Value-এর Row Group |
| `HAVING` | Group Filter |
| `COUNT()` | Row বা Non-NULL Value গণনা |
| `AVG()` | Average বের করা |
| `SUM()` | যোগফল বের করা |
| `ORDER BY` | Result Sort |
| `LIMIT` | সর্বোচ্চ Row সংখ্যা নির্ধারণ |
| `OFFSET` | শুরু থেকে নির্দিষ্ট Row বাদ |
| `DISTINCT` | Duplicate Result Row বাদ |
| `LEFT JOIN` | বাম Table-এর সব Row রাখা |
| `CREATE INDEX` | Query-তে Data খুঁজতে সাহায্য করা |

## সবচেয়ে গুরুত্বপূর্ণ Pattern

```sql
SELECT
    a.column_name,
    b.column_name
FROM table_a AS a
INNER JOIN table_b AS b
    ON a.foreign_key = b.primary_key
WHERE a.some_column = 'some_value'
ORDER BY a.id ASC
LIMIT 10;
```

এই Pattern বুঝতে পারলে অনেক বাস্তব JOIN Query লিখতে পারবে।

---

# 22. Practice Assignment

## Mission: University Management System

নিচের Table-গুলো ব্যবহার করে Assignment সমাধান করো।

### `departments`

| Column | Data Type |
|---|---|
| id | SERIAL PRIMARY KEY |
| department_name | VARCHAR(100) |

### `students`

| Column | Data Type |
|---|---|
| id | SERIAL PRIMARY KEY |
| name | VARCHAR(100) |
| age | INT |
| marks | NUMERIC(5,2) |
| department_id | INT REFERENCES departments(id) |

### `courses`

| Column | Data Type |
|---|---|
| id | SERIAL PRIMARY KEY |
| course_name | VARCHAR(100) |

### `enrollments`

| Column | Data Type |
|---|---|
| student_id | INT REFERENCES students(id) |
| course_id | INT REFERENCES courses(id) |
| enrolled_at | DATE |

## Beginner Tasks

1. Student-এর Name এবং Department Name একসঙ্গে দেখাও।
2. Student ID, Name, Age এবং Department Name দেখাও।
3. শুধু CSE Department-এর Student দেখাও।
4. সব Student-এর Department Name-সহ Age অনুযায়ী Descending Order-এ সাজাও।
5. বয়স অনুযায়ী সবচেয়ে বেশি বয়সী ৩ জন Student দেখাও।

## Intermediate Tasks

6. প্রতিটি Department-এ কতজন Student আছে তা বের করো।
7. প্রতিটি Department-এর Average Marks বের করো।
8. যেসব Department-এ ২ জনের বেশি Student আছে শুধু সেগুলো দেখাও।
9. `students`, `enrollments` এবং `courses` JOIN করে কোন Student কোন Course-এ Enroll করেছে তা দেখাও।
10. Student Name, Department Name, Course Name এবং Marks দিয়ে একটি Report তৈরি করো। শুধু CSE ও EEE Department দেখাবে এবং Marks অনুযায়ী Descending Order-এ সাজাবে।

## Challenge Tasks

11. প্রতিটি Department-এর Student সংখ্যা বের করে Student সংখ্যা অনুযায়ী Descending Order-এ সাজাও।
12. CSE Department-এর Average Marks ৮০-এর বেশি কি না, Query দিয়ে বের করো।
13. প্রতিটি Student কতটি Course-এ Enroll করেছে তা বের করো। (INNER JOIN ও GROUP BY ব্যবহার করো।)
14. কোন Course-এ সবচেয়ে বেশি Student Enroll করেছে তা বের করো।
15. Online Bookstore-এর `customers`, `orders` এবং `books` Table JOIN করে একটি Order Report তৈরি করো।

**অনুশীলনের নিয়ম:** প্রথমে Query নিজে লেখো। এরপর Result-এর প্রতিটি Row কেন এসেছে, সেটি ব্যাখ্যা করার চেষ্টা করো। শুধু Query কাজ করলেই শেখা সম্পূর্ণ হয় না; Join Condition কেন সঠিক, সেটিও বুঝতে হবে।

---

# 23. Assignment Solutions — নিজে চেষ্টা করার পর দেখবে

নিচের Solution-গুলো Assignment-এর ১–১৫ নম্বর Task-এর জন্য। Sample Database ও Column Name আগের অংশের মতো হলে Query-গুলো ব্যবহার করতে পারবে।

## Solution 1

```sql
SELECT
    s.name,
    d.department_name
FROM students s
INNER JOIN departments d
    ON s.department_id = d.id;
```

## Solution 2

```sql
SELECT
    s.id,
    s.name,
    s.age,
    d.department_name
FROM students s
INNER JOIN departments d
    ON s.department_id = d.id;
```

## Solution 3

```sql
SELECT
    s.name,
    d.department_name
FROM students s
INNER JOIN departments d
    ON s.department_id = d.id
WHERE d.department_name = 'CSE';
```

## Solution 4

```sql
SELECT
    s.name,
    s.age,
    d.department_name
FROM students s
INNER JOIN departments d
    ON s.department_id = d.id
ORDER BY s.age DESC, s.id ASC;
```

## Solution 5

```sql
SELECT
    s.name,
    s.age,
    d.department_name
FROM students s
INNER JOIN departments d
    ON s.department_id = d.id
ORDER BY s.age DESC, s.id ASC
LIMIT 3;
```

## Solution 6

```sql
SELECT
    d.department_name,
    COUNT(s.id) AS total_students
FROM departments d
INNER JOIN students s
    ON d.id = s.department_id
GROUP BY d.id, d.department_name;
```

## Solution 7

```sql
SELECT
    d.department_name,
    ROUND(AVG(s.marks), 2) AS average_marks
FROM departments d
INNER JOIN students s
    ON d.id = s.department_id
GROUP BY d.id, d.department_name;
```

## Solution 8

```sql
SELECT
    d.department_name,
    COUNT(s.id) AS total_students
FROM departments d
INNER JOIN students s
    ON d.id = s.department_id
GROUP BY d.id, d.department_name
HAVING COUNT(s.id) > 2;
```

## Solution 9

```sql
SELECT
    s.name AS student_name,
    c.course_name,
    e.enrolled_at
FROM enrollments e
INNER JOIN students s
    ON e.student_id = s.id
INNER JOIN courses c
    ON e.course_id = c.id
ORDER BY s.id, c.id;
```

## Solution 10

```sql
SELECT
    s.name AS student_name,
    d.department_name,
    c.course_name,
    s.marks
FROM enrollments e
INNER JOIN students s
    ON e.student_id = s.id
INNER JOIN courses c
    ON e.course_id = c.id
INNER JOIN departments d
    ON s.department_id = d.id
WHERE d.department_name IN ('CSE', 'EEE')
ORDER BY s.marks DESC, s.id ASC;
```

## Solution 11

```sql
SELECT
    d.department_name,
    COUNT(s.id) AS total_students
FROM departments d
INNER JOIN students s
    ON d.id = s.department_id
GROUP BY d.id, d.department_name
ORDER BY total_students DESC;
```

## Solution 12

```sql
SELECT
    d.department_name,
    ROUND(AVG(s.marks), 2) AS average_marks
FROM departments d
INNER JOIN students s
    ON d.id = s.department_id
WHERE d.department_name = 'CSE'
GROUP BY d.id, d.department_name
HAVING AVG(s.marks) > 80;
```

## Solution 13

```sql
SELECT
    s.id,
    s.name,
    COUNT(e.course_id) AS total_courses
FROM students s
INNER JOIN enrollments e
    ON s.id = e.student_id
GROUP BY s.id, s.name
ORDER BY total_courses DESC;
```

## Solution 14

```sql
SELECT
    c.id,
    c.course_name,
    COUNT(e.student_id) AS total_students
FROM courses c
INNER JOIN enrollments e
    ON c.id = e.course_id
GROUP BY c.id, c.course_name
ORDER BY total_students DESC, c.id ASC
LIMIT 1;
```

## Solution 15

```sql
SELECT
    c.first_name AS customer_name,
    o.order_id,
    b.title AS book_title,
    o.quantity,
    o.total_amount,
    o.order_date
FROM customers c
INNER JOIN orders o
    ON c.customer_id = o.customer_id
INNER JOIN books b
    ON o.book_id = b.book_id
ORDER BY o.order_date DESC, o.order_id DESC;
```

---

# শেষ কথা

এই পর্বে তুমি শিখেছ কীভাবে Foreign Key Relationship ব্যবহার করে একাধিক Table-এর Data একসঙ্গে আনতে হয়। INNER JOIN শুধু SQL-এর একটি Syntax নয়; এটি Relational Database থেকে বাস্তব তথ্য বের করার অন্যতম মৌলিক পদ্ধতি।

পরবর্তী সময়ে `LEFT JOIN`, `RIGHT JOIN`, `FULL OUTER JOIN`, `SELF JOIN` এবং বাস্তব Reporting Query শেখার সময় এই ধারণাগুলো কাজে লাগবে।

**শেখার সেরা পদ্ধতি:** প্রতিটি Query নিজে Execute করো, Result দেখো, তারপর নিজের ভাষায় ব্যাখ্যা করো কেন কোন Row এসেছে এবং কোন Row আসেনি।
