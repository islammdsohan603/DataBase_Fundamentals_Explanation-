# PostgreSQL Advanced Data Manipulation Techniques

## বাংলা শেখার গাইড: ALTER TABLE, Constraints, SELECT, ORDER BY, Aliases, WHERE, BETWEEN, IN, LIKE ও ILIKE

এই README-তে PostgreSQL শেখার সময় আলোচিত বিষয়গুলো এক জায়গায় সাজানো হয়েছে।
একদম প্রাথমিক ধারণা থেকে বাস্তব SQL উদাহরণ, সাধারণ ভুল, অনুশীলন এবং সমাধান
পর্যন্ত রাখা হয়েছে।

> **কার জন্য:** যারা PostgreSQL-এর SQL query লিখতে শিখছেন এবং Student
> Management System বা Library Management System-এর মতো ছোট প্রজেক্টে এগুলো
> ব্যবহার করতে চান।

------------------------------------------------------------------------

## সূচিপত্র

1.  [Database ও Table-এর প্রেক্ষাপট](#1-database-ও-table-এর-প্রেক্ষাপট)
2.  [ALTER TABLE কী](#2-alter-table-কী)
3.  [ALTER TABLE দিয়ে Column
    পরিবর্তন](#3-alter-table-দিয়ে-column-পরিবর্তন)
4.  [Constraints](#4-constraints)
5.  [Constraint দেখা ও মুছে ফেলা](#5-constraint-দেখা-ও-মুছে-ফেলা)
6.  [SELECT Basics](#6-select-basics)
7.  [ORDER BY দিয়ে Sorting](#7-order-by-দিয়ে-sorting)
8.  [Aliases](#8-aliases)
9.  [WHERE ও Comparison Operators](#9-where-ও-comparison-operators)
10. [BETWEEN ও NOT BETWEEN](#10-between-ও-not-between)
11. [IN ও NOT IN](#11-in-ও-not-in)
12. [AND, OR ও Parentheses](#12-and-or-ও-parentheses)
13. [LIKE ও ILIKE](#13-like-ও-ilike)
14. [Wildcard: % ও \_](#14-wildcard--ও-_)
15. [Common Mistakes](#15-common-mistakes)
16. [বাস্তব প্রজেক্টে ব্যবহার](#16-বাস্তব-প্রজেক্টে-ব্যবহার)
17. [Express + pg Parameterized
    Query](#17-express--pg-parameterized-query)
18. [Practice Assignment](#18-practice-assignment)
19. [Assignment Solutions](#19-assignment-solutions)
20. [দ্রুত Revision Cheat Sheet](#20-দ্রুত-revision-cheat-sheet)

------------------------------------------------------------------------

# 1. Database ও Table-এর প্রেক্ষাপট

Database হলো সম্পর্কিত তথ্য সংরক্ষণ ও ব্যবস্থাপনার একটি সংগঠিত ব্যবস্থা।
PostgreSQL একটি relational database management system (RDBMS)।

একটি table-এ তথ্য row এবং column আকারে থাকে।

উদাহরণ হিসেবে `students` table:

    id f_name   l_name     age gender   country
  ---- -------- -------- ----- -------- ------------
     1 Arafat   Rahman      22 Male     Bangladesh
     2 Riya     Akter       19 Female   Nepal
     3 Ahmed    Hasan       27 Male     USA
     4 Sakib    Islam       24 Male     Bangladesh
     5 Tanvir   Rahman      31 Male     India

এই README-তে উদাহরণগুলোতে `students` এবং `books` table ব্যবহার করা হয়েছে।
নিজের database-এ column-এর নাম আলাদা হলে query-তে নিজের column name
ব্যবহার করতে হবে।

------------------------------------------------------------------------

# 2. ALTER TABLE কী?

`ALTER TABLE` দিয়ে আগে থেকে তৈরি করা table-এর structure পরিবর্তন করা হয়।
যেমন:

-   নতুন column যোগ করা
-   column মুছে ফেলা
-   column-এর নাম পরিবর্তন করা
-   table-এর নাম পরিবর্তন করা
-   column-এর data type পরিবর্তন করা
-   default value বা constraint যোগ/পরিবর্তন করা

**Syntax:**

``` sql
ALTER TABLE table_name
action;
```

উদাহরণ:

``` sql
ALTER TABLE books
ADD COLUMN price NUMERIC(10, 2);
```

এটি `books` table-এ `price` নামে নতুন column যোগ করবে।

## 2.1 ADD COLUMN

``` sql
ALTER TABLE books
ADD COLUMN stock INTEGER;
```

নতুন `stock` column যোগ করে।

একাধিক column যোগ করা যায় আলাদা statement দিয়ে:

``` sql
ALTER TABLE books ADD COLUMN price NUMERIC(10, 2);
ALTER TABLE books ADD COLUMN stock INTEGER;
```

## 2.2 DROP COLUMN

``` sql
ALTER TABLE books
DROP COLUMN description;
```

`description` column এবং তার মধ্যে থাকা data table থেকে সরিয়ে দেয়। এটি
করার আগে নিশ্চিত হওয়া দরকার যে column-টি আর প্রয়োজন নেই।

## 2.3 RENAME COLUMN

``` sql
ALTER TABLE books
RENAME COLUMN author TO author_name;
```

Column-এর নাম পরিবর্তন করে। সাধারণত column-এর data অক্ষত থাকে।

## 2.4 RENAME TABLE

``` sql
ALTER TABLE books
RENAME TO library_books;
```

Table-এর নাম `books` থেকে `library_books` করে।

## 2.5 ALTER COLUMN TYPE

Column-এর data type পরিবর্তন করতে:

``` sql
ALTER TABLE books
ALTER COLUMN price TYPE NUMERIC(12, 2);
```

যদি পুরোনো data নতুন type-এ সরাসরি convert না হয়, `USING` দিয়ে conversion
expression দিতে হতে পারে:

``` sql
ALTER TABLE books
ALTER COLUMN price TYPE INTEGER
USING price::INTEGER;
```

সতর্কতা: `NUMERIC` থেকে `INTEGER`-এ গেলে decimal অংশ বাদ যেতে পারে।
Production database-এ type পরিবর্তনের আগে data পরীক্ষা ও backup জরুরি।

## 2.6 SET DEFAULT

``` sql
ALTER TABLE books
ALTER COLUMN stock SET DEFAULT 0;
```

ভবিষ্যতে `stock` না পাঠালে নতুন row-তে default হিসেবে `0` বসবে।

## 2.7 DROP DEFAULT

``` sql
ALTER TABLE books
ALTER COLUMN stock DROP DEFAULT;
```

ভবিষ্যতের insert-এর জন্য default value সরিয়ে দেয়। আগে থেকে থাকা row-এর
value পরিবর্তন করে না।

### TYPE বনাম SET DEFAULT

``` sql
-- Data type পরিবর্তন
ALTER TABLE books
ALTER COLUMN price TYPE NUMERIC(12, 2);

-- Default value নির্ধারণ
ALTER TABLE books
ALTER COLUMN price SET DEFAULT 100;
```

`TYPE` data type পরিবর্তন করে; `SET DEFAULT` নতুন row-তে ব্যবহারের default
value নির্ধারণ করে।

------------------------------------------------------------------------

# 3. ALTER TABLE দিয়ে Column পরিবর্তন

একটি `books` table-এ নিচের পরিবর্তনগুলো করা যেতে পারে:

``` sql
ALTER TABLE books ADD COLUMN price NUMERIC(10, 2);
ALTER TABLE books ADD COLUMN stock INTEGER;

ALTER TABLE books
ALTER COLUMN stock SET DEFAULT 0;

ALTER TABLE books
RENAME COLUMN author TO author_name;
```

### NOT NULL যোগ করার আগে সতর্কতা

``` sql
ALTER TABLE books
ALTER COLUMN title SET NOT NULL;
```

এটি সফল হওয়ার জন্য table-এর বিদ্যমান কোনো row-তে `title` NULL থাকা যাবে
না।

আগে পরীক্ষা:

``` sql
SELECT *
FROM books
WHERE title IS NULL;
```

যদি NULL row থাকে, আগে সেগুলো ঠিক করতে হবে। একইভাবে, populated table-এ
নতুন `NOT NULL` column যোগ করলে উপযুক্ত default বা অন্য migration strategy
দরকার হতে পারে।

------------------------------------------------------------------------

# 4. Constraints

Constraint হলো table-এর data-এর ওপর নির্দিষ্ট নিয়ম বা শর্ত। এটি invalid বা
অনাকাঙ্ক্ষিত data ঢোকা প্রতিরোধ করে।

## 4.1 NOT NULL

কোনো column-এ NULL value রাখা যাবে না।

``` sql
CREATE TABLE books (
    id SERIAL PRIMARY KEY,
    title VARCHAR(150) NOT NULL
);
```

আগে তৈরি table-এ:

``` sql
ALTER TABLE books
ALTER COLUMN title SET NOT NULL;
```

আবার NULL অনুমোদন করতে:

``` sql
ALTER TABLE books
ALTER COLUMN title DROP NOT NULL;
```

## 4.2 UNIQUE

একটি column-এর value duplicate হতে দেবে না।

``` sql
ALTER TABLE books
ADD CONSTRAINT books_isbn_unique UNIQUE (isbn);
```

PostgreSQL-এর সাধারণ UNIQUE constraint একাধিক NULL value অনুমোদন করতে
পারে। ISBN অবশ্যই দিতে হবে এবং duplicate হওয়া চলবে না---এমন হলে
`NOT NULL`-ও লাগবে:

``` sql
ALTER TABLE books
ALTER COLUMN isbn SET NOT NULL;

ALTER TABLE books
ADD CONSTRAINT books_isbn_unique UNIQUE (isbn);
```

## 4.3 PRIMARY KEY

প্রতিটি row-কে uniquely identify করে। এটি `UNIQUE` এবং `NOT NULL`---দুই
বৈশিষ্ট্য নিশ্চিত করে।

``` sql
CREATE TABLE books (
    id SERIAL PRIMARY KEY,
    title VARCHAR(150) NOT NULL
);
```

একটি table-এ একটি primary key constraint থাকে; সেটি একাধিক column নিয়ে
composite primary key হতে পারে।

## 4.4 FOREIGN KEY

একটি table-এর column অন্য table-এর key-এর সঙ্গে relationship তৈরি করে।

``` sql
CREATE TABLE authors (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

CREATE TABLE books (
    id SERIAL PRIMARY KEY,
    title VARCHAR(150) NOT NULL,
    author_id INTEGER REFERENCES authors(id)
);
```

এখানে `books.author_id` এমন author-এর id নির্দেশ করবে, যা `authors`
table-এ আছে।

আগে তৈরি table-এ:

``` sql
ALTER TABLE books
ADD CONSTRAINT books_author_fk
FOREIGN KEY (author_id)
REFERENCES authors(id);
```

### ON DELETE আচরণ

Foreign key-এর referenced row delete হলে কী হবে, তা নির্ধারণ করা যায়।

``` sql
FOREIGN KEY (author_id)
REFERENCES authors(id)
ON DELETE SET NULL
```

সাধারণ বিকল্প:

-   `RESTRICT`: referenced row delete করতে বাধা দেয়, যদি referencing row
    থাকে।
-   `CASCADE`: parent row delete হলে সংশ্লিষ্ট child row-ও delete হয়।
-   `SET NULL`: child table-এর foreign key NULL করে।
-   `SET DEFAULT`: child foreign key default value নেয়।
-   `NO ACTION`: constraint check-এর সময় reference অক্ষত না থাকলে
    operation ব্যর্থ হয়; PostgreSQL-এ এটি default আচরণ।

`SET NULL` ব্যবহার করতে হলে foreign key column-এ NULL অনুমোদিত থাকতে হবে।
`SET DEFAULT`-এর default value-টিও valid referenced row নির্দেশ করতে হবে,
যদি foreign key constraint বজায় রাখতে হয়।

## 4.5 CHECK

কোনো value নির্দিষ্ট শর্ত পূরণ করছে কি না যাচাই করে।

``` sql
ALTER TABLE books
ADD CONSTRAINT books_price_check
CHECK (price >= 0);
```

এখন negative price গ্রহণযোগ্য হবে না।

Stock negative হওয়া বন্ধ করতে:

``` sql
ALTER TABLE books
ADD CONSTRAINT books_stock_check
CHECK (stock >= 0);
```

**মনে রাখবে:** `CHECK (price >= 0)` একা NULL আটকায় না। price বাধ্যতামূলক
হলে `NOT NULL`-ও যোগ করতে হবে।

## 4.6 DEFAULT

কোনো column-এ insert করার সময় value না দিলে default value ব্যবহার হয়।

``` sql
ALTER TABLE books
ALTER COLUMN stock SET DEFAULT 0;
```

উদাহরণ:

``` sql
INSERT INTO books (title, price)
VALUES ('PostgreSQL Basics', 450);
```

যদি `stock`-এর default `0` থাকে, নতুন row-তে stock হবে `0`। তবে স্পষ্টভাবে
`NULL` পাঠালে default প্রয়োগ হয় না।

------------------------------------------------------------------------

# 5. Constraint দেখা ও মুছে ফেলা

## 5.1 একটি table-এর constraints দেখা

``` sql
SELECT
    conname AS constraint_name,
    contype AS constraint_type
FROM pg_constraint
WHERE conrelid = 'books'::regclass;
```

`contype`-এর সাধারণ মান:

  Code   অর্থ
  ------ -------------
  `p`    Primary Key
  `f`    Foreign Key
  `u`    Unique
  `c`    Check
  `x`    Exclusion

শুধু UNIQUE constraint দেখতে:

``` sql
SELECT conname, contype
FROM pg_constraint
WHERE conrelid = 'books'::regclass
  AND contype = 'u';
```

## 5.2 Constraint মুছে ফেলা

``` sql
ALTER TABLE books
DROP CONSTRAINT books_stock_check;
```

Constraint-এর নাম database-এ কী আছে, আগে query করে দেখে নেওয়া ভালো।
PostgreSQL auto-generated constraint name তৈরি করতে পারে; নাম সবসময়
নিজের অনুমান অনুযায়ী নাও হতে পারে।

**গুরুত্বপূর্ণ:** UNIQUE constraint drop করলে column drop হয় না। একইভাবে
`NOT NULL` আলাদা column property; UNIQUE constraint drop করলেই
`NOT NULL` উঠে যায় না।

------------------------------------------------------------------------

# 6. SELECT Basics

`SELECT` দিয়ে table থেকে data পড়া বা retrieve করা হয়।

## 6.1 সব column দেখা

``` sql
SELECT *
FROM students;
```

`*` মানে সব column।

## 6.2 নির্দিষ্ট column দেখা

``` sql
SELECT f_name, l_name, age, gender, country
FROM students;
```

প্রয়োজনীয় column-গুলোই দেখায়। বাস্তব application-এ অপ্রয়োজনীয় সব column না
নিয়ে নির্দিষ্ট column নির্বাচন করা ভালো।

## 6.3 একটি column দেখা

``` sql
SELECT age
FROM students;
```

এতে শুধু age column দেখাবে; student-এর নাম দেখাবে না।

------------------------------------------------------------------------

# 7. ORDER BY দিয়ে Sorting

`ORDER BY` result-এর row সাজানোর জন্য ব্যবহৃত হয়।

## 7.1 ASC --- ছোট থেকে বড় / A থেকে Z

``` sql
SELECT *
FROM students
ORDER BY age ASC;
```

`ASC` default, তাই এটিও একই:

``` sql
SELECT *
FROM students
ORDER BY age;
```

## 7.2 DESC --- বড় থেকে ছোট / Z থেকে A

``` sql
SELECT *
FROM students
ORDER BY age DESC;
```

## 7.3 একাধিক column দিয়ে Sorting

``` sql
SELECT *
FROM students
ORDER BY country ASC, age ASC;
```

প্রথমে country অনুযায়ী সাজাবে। একই country-এর মধ্যে age অনুযায়ী সাজাবে।

## 7.4 NULL-এর অবস্থান

PostgreSQL-এ default হিসেবে:

-   `ASC`: NULL সাধারণত শেষে থাকে (`NULLS LAST`)
-   `DESC`: NULL সাধারণত শুরুতে থাকে (`NULLS FIRST`)

নিজে নির্ধারণ করতে:

``` sql
SELECT *
FROM students
ORDER BY age ASC NULLS LAST;
```

অথবা:

``` sql
SELECT *
FROM students
ORDER BY age DESC NULLS LAST;
```

------------------------------------------------------------------------

# 8. Aliases

Alias হলো query result-এ column বা table-এর সাময়িক বিকল্প নাম। এটি
database-এর আসল column বা table name পরিবর্তন করে না।

## 8.1 Column Alias

``` sql
SELECT
    f_name AS first_name,
    l_name AS last_name,
    age AS student_age
FROM students;
```

`AS` বাদ দিয়েও লেখা যায়:

``` sql
SELECT f_name first_name
FROM students;
```

তবে readability-এর জন্য `AS` ব্যবহার করা ভালো।

## 8.2 Calculated Column Alias

``` sql
SELECT
    title,
    price,
    stock,
    price * stock AS total_stock_value
FROM books;
```

এখানে `total_stock_value` query result-এ হিসাব করা নতুন label; table-এ
নতুন column তৈরি হয় না।

## 8.3 Table Alias

``` sql
SELECT s.f_name, s.l_name
FROM students AS s;
```

বড় query বা JOIN-এ table alias query ছোট ও পরিষ্কার করে।

------------------------------------------------------------------------

# 9. WHERE ও Comparison Operators

`WHERE` নির্দিষ্ট শর্ত পূরণ করা row-গুলো filter করে।

## 9.1 Comparison Operators

  Operator   অর্থ             উদাহরণ
  ---------- --------------- -------------
  `=`        সমান            `age = 20`
  `!=`       সমান নয়         `age != 20`
  `<>`       সমান নয়         `age <> 20`
  `>`        বড়              `age > 20`
  `<`        ছোট             `age < 20`
  `>=`       বড় অথবা সমান    `age >= 20`
  `<=`       ছোট অথবা সমান   `age <= 20`

`!=` এবং `<>` PostgreSQL-এ not-equal বোঝায়; SQL standard-এ `<>` প্রচলিত।

## 9.2 উদাহরণ

২০ বছরের বেশি বয়সী:

``` sql
SELECT *
FROM students
WHERE age > 20;
```

২৫ বা তার বেশি:

``` sql
SELECT *
FROM students
WHERE age >= 25;
```

বাংলাদেশ ছাড়া অন্য দেশ:

``` sql
SELECT *
FROM students
WHERE country <> 'Bangladesh';
```

মনে রাখবে, `country` যদি NULL হয়, `country <> 'Bangladesh'` সেই row-কে
true হিসেবে গণ্য করে না। NULL আলাদাভাবে খুঁজতে `IS NULL` বা `IS NOT NULL`
ব্যবহার করো।

``` sql
SELECT *
FROM students
WHERE country IS NULL;
```

------------------------------------------------------------------------

# 10. BETWEEN ও NOT BETWEEN

`BETWEEN` কোনো value একটি inclusive range-এর মধ্যে আছে কি না পরীক্ষা করে।
অর্থাৎ দুই প্রান্তের value-ও অন্তর্ভুক্ত।

## 10.1 BETWEEN

``` sql
SELECT *
FROM students
WHERE age BETWEEN 18 AND 25;
```

এটি ১৮ থেকে ২৫ পর্যন্ত বয়স দেখাবে---১৮ এবং ২৫-সহ।

এটির সমতুল্য:

``` sql
SELECT *
FROM students
WHERE age >= 18 AND age <= 25;
```

## 10.2 NOT BETWEEN

``` sql
SELECT *
FROM students
WHERE age NOT BETWEEN 18 AND 25;
```

১৮ থেকে ২৫-এর বাইরের বয়স দেখাবে।

### Date ও Timestamp-এর ক্ষেত্রে সতর্কতা

যদি `created_at` timestamp column হয়, তাহলে:

``` sql
WHERE created_at BETWEEN '2026-01-01' AND '2026-12-31'
```

শেষ দিনের পুরো সময় অন্তর্ভুক্ত নাও হতে পারে, কারণ `'2026-12-31'` timestamp
হিসেবে সাধারণত দিনের শুরু বোঝায়।

পুরো বছর নিতে half-open range ব্যবহার করো:

``` sql
SELECT *
FROM books
WHERE created_at >= TIMESTAMP '2026-01-01 00:00:00'
  AND created_at <  TIMESTAMP '2027-01-01 00:00:00';
```

------------------------------------------------------------------------

# 11. IN ও NOT IN

একটি column একাধিক নির্দিষ্ট value-এর যেকোনো একটির সমান কি না পরীক্ষা করতে
`IN` ব্যবহার করা হয়।

## 11.1 IN

``` sql
SELECT *
FROM students
WHERE country IN ('Bangladesh', 'Nepal', 'USA');
```

এটি তিনটি দেশের যেকোনো একটির শিক্ষার্থী দেখাবে।

এটির সমতুল্য:

``` sql
SELECT *
FROM students
WHERE country = 'Bangladesh'
   OR country = 'Nepal'
   OR country = 'USA';
```

## 11.2 NOT IN

``` sql
SELECT *
FROM students
WHERE country NOT IN ('Bangladesh', 'Nepal', 'USA');
```

উল্লেখ করা দেশগুলো বাদে অন্য country দেখাবে।

### NOT IN এবং NULL-এর সতর্কতা

`NOT IN`-এর তালিকায় NULL থাকলে ফলাফল অপ্রত্যাশিত হতে পারে। উদাহরণ:

``` sql
WHERE country NOT IN ('Bangladesh', NULL)
```

এটি সাধারণভাবে প্রত্যাশিত row ফেরত দেবে না, কারণ comparison `UNKNOWN` হতে
পারে।

তাই তালিকায় NULL রেখো না। Subquery থেকে list এলে NULL থাকার সম্ভাবনাও
পরীক্ষা করো। প্রয়োজন অনুযায়ী `NOT EXISTS` ব্যবহার করা যায়।

------------------------------------------------------------------------

# 12. AND, OR ও Parentheses

একাধিক শর্ত একসঙ্গে ব্যবহার করতে `AND` এবং `OR` কাজে লাগে।

## 12.1 AND

সব শর্ত true হতে হবে।

``` sql
SELECT *
FROM students
WHERE age > 20
  AND country = 'Nepal';
```

২০ বছরের বেশি বয়সী এবং Nepal-এর শিক্ষার্থী দেখাবে।

## 12.2 OR

যেকোনো একটি শর্ত true হলেই row আসবে।

``` sql
SELECT *
FROM students
WHERE age < 20
   OR age > 25;
```

২০ বছরের কম অথবা ২৫ বছরের বেশি বয়সী শিক্ষার্থী দেখাবে।

## 12.3 AND ও OR একসঙ্গে

``` sql
SELECT *
FROM students
WHERE age BETWEEN 20 AND 30
  AND country IN ('Bangladesh', 'Nepal');
```

২০--৩০ বছর বয়সী এবং Bangladesh অথবা Nepal-এর শিক্ষার্থী দেখাবে।

জটিল শর্তে parentheses ব্যবহার করো:

``` sql
SELECT *
FROM students
WHERE (country = 'Bangladesh' OR country = 'Nepal')
  AND age >= 20;
```

এতে কোন শর্ত আগে একসঙ্গে বিবেচিত হবে, তা পরিষ্কার থাকে।

------------------------------------------------------------------------

# 13. LIKE ও ILIKE

`LIKE` এবং `ILIKE` text-এর মধ্যে pattern খুঁজতে ব্যবহৃত হয়।

-   `LIKE`: case-sensitive pattern matching।
-   `ILIKE`: PostgreSQL-এ case-insensitive pattern matching।

## 13.1 LIKE

``` sql
SELECT *
FROM students
WHERE f_name LIKE 'A%';
```

এটি uppercase `A` দিয়ে শুরু হওয়া নাম খুঁজবে। `LIKE`-এ `A` এবং `a` আলাদা।

## 13.2 ILIKE

``` sql
SELECT *
FROM students
WHERE f_name ILIKE 'a%';
```

এটি `A` বা `a`---দুই ধরনের শুরু match করবে।

## 13.3 LIKE vs ILIKE

  বিষয়                  LIKE    ILIKE
  --------------------- ------- ---------------
  Case-sensitive        হ্যাঁ     না
  Uppercase/lowercase   আলাদা   একইভাবে match
  Pattern matching      হ্যাঁ     হ্যাঁ
  PostgreSQL-এ আছে      হ্যাঁ     হ্যাঁ

`ILIKE` PostgreSQL-এর operator; সব database-এ একইভাবে পাওয়া যায় না।

------------------------------------------------------------------------

# 14. Wildcard: % ও \_

LIKE/ILIKE pattern-এ wildcard ব্যবহার করা হয়।

## 14.1 `%` --- Zero or more characters

`%` শূন্য, একটি অথবা একাধিক যেকোনো character match করতে পারে।

  Pattern     অর্থ
  ----------- -----------------------
  `'A%'`      A দিয়ে শুরু
  `'%A'`      A দিয়ে শেষ
  `'%A%'`     যেকোনো জায়গায় A আছে
  `'%rah%'`   যেকোনো জায়গায় rah আছে
  `'rah%'`    rah দিয়ে শুরু
  `'%rah'`    rah দিয়ে শেষ

উদাহরণ:

``` sql
-- A দিয়ে শুরু
SELECT * FROM students
WHERE f_name LIKE 'A%';

-- n দিয়ে শেষ
SELECT * FROM students
WHERE f_name LIKE '%n';

-- নামের মধ্যে rah আছে
SELECT * FROM students
WHERE f_name LIKE '%rah%';
```

## 14.2 `_` --- Exactly one character

`_` ঠিক একটি যেকোনো character match করে।

``` sql
SELECT *
FROM students
WHERE f_name LIKE '_a%';
```

দ্বিতীয় character `a` এমন নাম match করবে।

ঠিক পাঁচটি character-এর নাম:

``` sql
SELECT *
FROM students
WHERE f_name LIKE '_____';
```

এখানে পাঁচটি underscore মানে পাঁচটি character।

## 14.3 বাস্তব উদাহরণ: Books Search

বইয়ের title-এ JavaScript আছে:

``` sql
SELECT *
FROM books
WHERE title ILIKE '%javascript%';
```

Author-এর নামে Rahman আছে:

``` sql
SELECT *
FROM books
WHERE author_name ILIKE '%rahman%';
```

Title `programming` দিয়ে শুরু:

``` sql
SELECT *
FROM books
WHERE title ILIKE 'programming%';
```

------------------------------------------------------------------------

# 15. Common Mistakes

## ভুল ১: `TYPE DEFAULT` লেখা

ভুল:

``` sql
ALTER TABLE books
ALTER COLUMN price TYPE DEFAULT 100;
```

সঠিক:

``` sql
ALTER TABLE books
ALTER COLUMN price SET DEFAULT 100;
```

`TYPE` data type পরিবর্তন করে; `SET DEFAULT` default value নির্ধারণ করে।

## ভুল ২: `=` দিয়ে wildcard ব্যবহার

ভুল:

``` sql
SELECT *
FROM students
WHERE f_name = '%A%';
```

সঠিক:

``` sql
SELECT *
FROM students
WHERE f_name LIKE '%A%';
```

`=` exact equality পরীক্ষা করে; wildcard pattern matching করে না।

## ভুল ৩: `LIKE 'rah'` দিয়ে contains খোঁজা

``` sql
WHERE f_name LIKE 'rah'
```

এটি ঠিক `rah` string-এর সঙ্গে match করে; নামের মধ্যে rah আছে এমন সব নাম
নয়।

সঠিক:

``` sql
WHERE f_name LIKE '%rah%';
```

## ভুল ৪: Contains-এর জায়গায় starts-with pattern

``` sql
WHERE country ILIKE 'land%';
```

এটি `land` দিয়ে শুরু হওয়া country খোঁজে।

যেকোনো জায়গায় `land` খুঁজতে:

``` sql
WHERE country ILIKE '%land%';
```

## ভুল ৫: ভুল column ব্যবহার

Task-এ `f_name` চাওয়া হলে `l_name` ব্যবহার করলে query চললেও কাঙ্ক্ষিত ফল
আসবে না।

## ভুল ৬: NOT NULL যোগ করার আগে existing data না দেখা

``` sql
ALTER TABLE books
ALTER COLUMN title SET NOT NULL;
```

আগে NULL row আছে কি না পরীক্ষা করো:

``` sql
SELECT *
FROM books
WHERE title IS NULL;
```

## ভুল ৭: `NOT IN`-এ NULL

`NOT IN` list বা subquery result-এ NULL থাকলে ফলাফল বিভ্রান্তিকর হতে পারে।
NULL বাদ দাও অথবা প্রয়োজন অনুযায়ী `NOT EXISTS` ব্যবহার করো।

------------------------------------------------------------------------

# 16. বাস্তব প্রজেক্টে ব্যবহার

## 16.1 Student Management System

বয়স অনুযায়ী student খোঁজা:

``` sql
SELECT id, f_name, l_name, age
FROM students
WHERE age BETWEEN 18 AND 25
ORDER BY age ASC;
```

নির্দিষ্ট দেশগুলোর student:

``` sql
SELECT *
FROM students
WHERE country IN ('Bangladesh', 'Nepal', 'India');
```

নামের অংশ দিয়ে search:

``` sql
SELECT *
FROM students
WHERE f_name ILIKE '%rah%';
```

## 16.2 Library Management System

স্টকে থাকা বই:

``` sql
SELECT title, stock
FROM books
WHERE stock > 0
ORDER BY stock DESC;
```

দামের range:

``` sql
SELECT title, price
FROM books
WHERE price BETWEEN 100 AND 500
ORDER BY price ASC;
```

কম stock-এর বই:

``` sql
SELECT title, stock
FROM books
WHERE stock <= 5;
```

Author name দিয়ে search:

``` sql
SELECT *
FROM books
WHERE author_name ILIKE '%rahman%';
```

------------------------------------------------------------------------

# 17. Express + pg Parameterized Query

Node.js/Express application-এ PostgreSQL query করার সময় user input
সরাসরি SQL string-এর সঙ্গে জোড়া লাগানো উচিত নয়। Parameterized query
ব্যবহার করো।

## 17.1 BETWEEN

``` ts
const result = await pool.query(
  `SELECT *
   FROM books
   WHERE price BETWEEN $1 AND $2`,
  [minPrice, maxPrice]
);
```

এখানে `$1` এবং `$2` parameter placeholder। User input আলাদা parameter
হিসেবে পাঠানো হয়।

## 17.2 IN-এর বিকল্প: ANY

Array parameter ব্যবহার করে:

``` ts
const countries = ["Bangladesh", "Nepal", "India"];

const result = await pool.query(
  `SELECT *
   FROM students
   WHERE country = ANY($1::text[])`,
  [countries]
);
```

`ANY` array-এর যেকোনো একটি value-এর সঙ্গে match হলে row ফেরত দেয়।

## 17.3 LIKE / ILIKE Search

``` ts
const searchTerm = "rah";

const result = await pool.query(
  `SELECT *
   FROM students
   WHERE f_name ILIKE $1`,
  [`%${searchTerm}%`]
);
```

এখানে parameterized query SQL injection-এর ঝুঁকি কমায়। তবে `%` এবং `_`
নিজেরাও pattern wildcard; user যদি এগুলোকে সাধারণ অক্ষর হিসেবে search করতে
চায়, সেগুলো escape করার আলাদা logic লাগবে।

------------------------------------------------------------------------

# 18. Practice Assignment

নিচের assignment-গুলো `students` table-এর জন্য। ধরে নেওয়া হয়েছে table-এ
`id`, `f_name`, `l_name`, `age`, `gender`, `country` column আছে।

## Part A: ALTER TABLE ও Constraints

1.  `books` table-এ `price NUMERIC(10,2)` column যোগ করো।
2.  `books` table-এ `stock INTEGER` column যোগ করো।
3.  `title` column-এ NOT NULL যোগ করো।
4.  `stock`-এর default value `0` নির্ধারণ করো।
5.  `author` column-এর নাম `author_name` করো।
6.  `description` column যোগ করো।
7.  `description` column মুছে ফেলো।
8.  `isbn` নামে `VARCHAR(100)` column যোগ করো এবং সেটি NOT NULL ও UNIQUE
    করো।
9.  `price` negative হতে পারবে না---এমন CHECK constraint যোগ করো।
10. `stock` negative হতে পারবে না---এমন CHECK constraint যোগ করো।

## Part B: SELECT ও ORDER BY

1.  `students` table-এর সব row দেখাও।
2.  শুধু `f_name`, `l_name`, `age`, `gender`, `country` দেখাও।
3.  শুধু `age` দেখাও এবং ascending order-এ সাজাও।
4.  বয়স descending order-এ সাজাও।
5.  `f_name`-কে `first_name` এবং `l_name`-কে `last_name` alias দাও।
6.  `age`-কে `student_age` alias দাও।
7.  country alphabetically সাজাও।
8.  প্রথমে country ASC, তারপর age ASC অনুযায়ী সাজাও।

## Part C: Comparison, BETWEEN ও IN

1.  ২০ বছরের বেশি বয়সী শিক্ষার্থী দেখাও।
2.  ২৫ বা তার বেশি বয়সী শিক্ষার্থী দেখাও।
3.  Bangladesh ছাড়া অন্য দেশের শিক্ষার্থী দেখাও।
4.  ১৮ থেকে ২৫ বছর বয়সী শিক্ষার্থী দেখাও।
5.  ২০ থেকে ৩০ বছরের বাইরের শিক্ষার্থী দেখাও।
6.  Bangladesh, India, Nepal-এর শিক্ষার্থী দেখাও।
7.  Bangladesh ও India বাদে অন্য দেশের শিক্ষার্থী দেখাও।
8.  ২০ বছরের বেশি এবং Nepal-এর শিক্ষার্থী দেখাও।
9.  ২০ বছরের কম অথবা ২৫ বছরের বেশি শিক্ষার্থী দেখাও।
10. ২০--৩০ বছর বয়সী এবং Bangladesh অথবা India-এর শিক্ষার্থী দেখাও।

## Part D: LIKE ও ILIKE

1.  `f_name` A দিয়ে শুরু---এমন শিক্ষার্থী খুঁজে বের করো।
2.  `f_name` n দিয়ে শেষ---এমন শিক্ষার্থী খুঁজে বের করো।
3.  `f_name`-এর মধ্যে `rah` আছে---এমন শিক্ষার্থী খুঁজে বের করো।
4.  `f_name`-এর দ্বিতীয় character `a`---এমন শিক্ষার্থী খুঁজে বের করো।
5.  `l_name` S দিয়ে শুরু---এমন শিক্ষার্থী খুঁজে বের করো।
6.  `f_name` a দিয়ে শুরু---এমন শিক্ষার্থী `ILIKE` দিয়ে খুঁজে বের করো।
7.  `country`-এর মধ্যে `land` আছে---এমন country খুঁজে বের করো।
8.  ঠিক পাঁচটি character-এর `f_name` খুঁজে বের করো।

------------------------------------------------------------------------

# 19. Assignment Solutions

নিজে চেষ্টা করার পর এই অংশ দেখো।

## Part A: ALTER TABLE ও Constraints

``` sql
-- 1
ALTER TABLE books
ADD COLUMN price NUMERIC(10, 2);

-- 2
ALTER TABLE books
ADD COLUMN stock INTEGER;

-- 3
ALTER TABLE books
ALTER COLUMN title SET NOT NULL;

-- 4
ALTER TABLE books
ALTER COLUMN stock SET DEFAULT 0;

-- 5
ALTER TABLE books
RENAME COLUMN author TO author_name;

-- 6
ALTER TABLE books
ADD COLUMN description TEXT;

-- 7
ALTER TABLE books
DROP COLUMN description;

-- 8
ALTER TABLE books
ADD COLUMN isbn VARCHAR(100);

ALTER TABLE books
ALTER COLUMN isbn SET NOT NULL;

ALTER TABLE books
ADD CONSTRAINT books_isbn_unique UNIQUE (isbn);

-- 9
ALTER TABLE books
ADD CONSTRAINT books_price_check CHECK (price >= 0);

-- 10
ALTER TABLE books
ADD CONSTRAINT books_stock_check CHECK (stock >= 0);
```

**নোট:** Part A-এর statement-গুলো আলাদা আলাদা সময়ে চালানোর জন্য লেখা। একই
database-এ আগে থেকে column বা constraint থাকলে একই statement আবার চালালে
error হতে পারে। Existing row থাকলে `NOT NULL` বা UNIQUE constraint যোগ
করার আগে data যাচাই করতে হবে।

## Part B: SELECT ও ORDER BY

``` sql
-- 1
SELECT * FROM students;

-- 2
SELECT f_name, l_name, age, gender, country
FROM students;

-- 3
SELECT age
FROM students
ORDER BY age ASC;

-- 4
SELECT *
FROM students
ORDER BY age DESC;

-- 5
SELECT
    f_name AS first_name,
    l_name AS last_name
FROM students;

-- 6
SELECT age AS student_age
FROM students;

-- 7
SELECT *
FROM students
ORDER BY country ASC;

-- 8
SELECT *
FROM students
ORDER BY country ASC, age ASC;
```

## Part C: Comparison, BETWEEN ও IN

``` sql
-- 1
SELECT * FROM students
WHERE age > 20;

-- 2
SELECT * FROM students
WHERE age >= 25;

-- 3
SELECT * FROM students
WHERE country <> 'Bangladesh';

-- 4
SELECT * FROM students
WHERE age BETWEEN 18 AND 25;

-- 5
SELECT * FROM students
WHERE age NOT BETWEEN 20 AND 30;

-- 6
SELECT * FROM students
WHERE country IN ('Bangladesh', 'India', 'Nepal');

-- 7
SELECT * FROM students
WHERE country NOT IN ('Bangladesh', 'India');

-- 8
SELECT * FROM students
WHERE age > 20 AND country = 'Nepal';

-- 9
SELECT * FROM students
WHERE age < 20 OR age > 25;

-- 10
SELECT * FROM students
WHERE age BETWEEN 20 AND 30
  AND country IN ('Bangladesh', 'India');
```

## Part D: LIKE ও ILIKE

``` sql
-- 1
SELECT * FROM students
WHERE f_name LIKE 'A%';

-- 2
SELECT * FROM students
WHERE f_name LIKE '%n';

-- 3
SELECT * FROM students
WHERE f_name LIKE '%rah%';

-- 4
SELECT * FROM students
WHERE f_name LIKE '_a%';

-- 5
SELECT * FROM students
WHERE l_name LIKE 'S%';

-- 6
SELECT * FROM students
WHERE f_name ILIKE 'a%';

-- 7
SELECT * FROM students
WHERE country ILIKE '%land%';

-- 8
SELECT * FROM students
WHERE f_name LIKE '_____';
```

------------------------------------------------------------------------

# 20. দ্রুত Revision Cheat Sheet

  বিষয়                      SQL
  ------------------------- -------------------------------------
  সব data                   `SELECT * FROM students;`
  নির্দিষ্ট column            `SELECT f_name, age FROM students;`
  ছোট থেকে বড়               `ORDER BY age ASC`
  বড় থেকে ছোট               `ORDER BY age DESC`
  Column alias              `age AS student_age`
  Table alias               `students AS s`
  শর্ত দিয়ে filter           `WHERE age > 20`
  সমান নয়                   `<>` বা `!=`
  Range-এর মধ্যে             `BETWEEN 18 AND 25`
  Range-এর বাইরে            `NOT BETWEEN 18 AND 25`
  একাধিক নির্দিষ্ট value      `IN ('A', 'B')`
  নির্দিষ্ট value বাদ         `NOT IN ('A', 'B')`
  সব শর্ত সত্য                `AND`
  যেকোনো একটি সত্য           `OR`
  A দিয়ে শুরু                 `LIKE 'A%'`
  A দিয়ে শেষ                `LIKE '%A'`
  A আছে                     `LIKE '%A%'`
  Case-insensitive search   `ILIKE '%a%'`
  একটি character            `_`
  শূন্য বা একাধিক character   `%`
  Column যোগ                `ALTER TABLE ... ADD COLUMN`
  Column মুছা                `ALTER TABLE ... DROP COLUMN`
  Column rename             `ALTER TABLE ... RENAME COLUMN`
  Data type পরিবর্তন         `ALTER COLUMN ... TYPE`
  Default নির্ধারণ           `ALTER COLUMN ... SET DEFAULT`
  Default সরানো             `ALTER COLUMN ... DROP DEFAULT`
  Constraint যোগ            `ADD CONSTRAINT`
  Constraint সরানো          `DROP CONSTRAINT`

------------------------------------------------------------------------

## শেখার জন্য কিছু পরামর্শ

1.  প্রতিটি query নিজে PostgreSQL-এ লিখে চালাও।
2.  `SELECT *` দিয়ে শুরু করলেও পরে প্রয়োজনীয় column নির্দিষ্ট করে query লেখার
    অভ্যাস করো।
3.  `BETWEEN`-এর দুই প্রান্ত অন্তর্ভুক্ত হয়---এটি মনে রাখো।
4.  `LIKE` ও `ILIKE`-এর case sensitivity পার্থক্য বুঝে ব্যবহার করো।
5.  `ALTER TABLE` চালানোর আগে existing data ও constraint-এর প্রভাব যাচাই
    করো।
6.  বাস্তব project-এ user input-এর জন্য parameterized query ব্যবহার করো।
7.  Production database পরিবর্তনের আগে backup এবং migration পরিকল্পনা
    রাখো।

**শেষ কথা:** SQL শেখার সবচেয়ে ভালো উপায় হলো query মুখস্থ না করে প্রতিটি
clause কী কাজ করছে তা বোঝা, নিজে query লেখা, ভুল দেখা এবং সংশোধন করা।
