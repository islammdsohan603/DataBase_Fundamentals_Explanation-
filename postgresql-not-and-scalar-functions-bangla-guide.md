# PostgreSQL: NOT Operator & Scalar Functions

## Basic থেকে Advanced --- বাংলা গাইড

এই গাইডে PostgreSQL-এর `NOT` operator এবং Scalar Functions ধারণা,
syntax, বাস্তব উদাহরণ, NULL handling, performance এবং practice
assignment-সহ আলোচনা করা হয়েছে।

## সূচিপত্র

1.  [শেখার লক্ষ্য](#শেখার-লক্ষ্য)
2.  [Sample Tables](#sample-tables)
3.  [NOT Operator](#not-operator)
4.  [NOT এবং NULL: Three-Valued Logic](#not-এবং-null-three-valued-logic)
5.  [NOT EXISTS ও IS DISTINCT FROM](#not-exists-ও-is-distinct-from)
6.  [Scalar Function কী](#scalar-function-কী)
7.  [String Functions](#string-functions)
8.  [Numeric Functions](#numeric-functions)
9.  [Date and Time Functions](#date-and-time-functions)
10. [NULL-handling Expressions](#null-handling-expressions)
11. [Type Conversion](#type-conversion)
12. [Nested Functions ও Project
    Examples](#nested-functions-ও-project-examples)
13. [Performance ও Index](#performance-ও-index)
14. [Common Mistakes](#common-mistakes)
15. [Practice Assignment](#practice-assignment)
16. [সমাধান](#সমাধান)
17. [Quick Cheat Sheet](#quick-cheat-sheet)

------------------------------------------------------------------------

## শেখার লক্ষ্য

এই অধ্যায় শেষে আপনি পারবেন: - `NOT` দিয়ে condition-এর বিপরীত ফল বের
করতে। - `NOT IN`, `NOT BETWEEN`, `NOT LIKE`, `IS NOT NULL` ব্যবহার
করতে। - `TRUE`, `FALSE`, `UNKNOWN` এবং NULL-এর আচরণ বুঝতে। - String,
numeric, date/time function দিয়ে query result তৈরি করতে। - `COALESCE`,
`NULLIF`, `CAST` ব্যবহার করতে। - একাধিক function nested করে বাস্তব query
লিখতে। - Function এবং index-এর সম্পর্ক সম্পর্কে ধারণা পেতে।

## Sample Tables

উদাহরণগুলোতে `students` এবং `books` table ব্যবহার করা হয়েছে।

``` sql
CREATE TABLE students (
    id SERIAL PRIMARY KEY,
    f_name VARCHAR(50),
    l_name VARCHAR(50),
    age INTEGER,
    gender VARCHAR(20),
    country VARCHAR(50),
    email VARCHAR(120),
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE books (
    id SERIAL PRIMARY KEY,
    title VARCHAR(150) NOT NULL,
    author_name VARCHAR(100),
    price NUMERIC(10, 2),
    stock INTEGER DEFAULT 0,
    published_at DATE
);
```

Sample data:

``` sql
INSERT INTO students (f_name, l_name, age, gender, country, email)
VALUES
('Rahim', 'Ahmed', 22, 'Male', 'Bangladesh', 'rahim@example.com'),
('Karim', 'Hasan', 19, 'Male', 'Bangladesh', 'karim@example.com'),
('Ayesha', 'Khan', 25, 'Female', 'India', 'ayesha@example.com'),
('Nadia', 'Islam', 28, 'Female', NULL, 'nadia@example.com'),
('John', 'Smith', 21, 'Male', 'USA', NULL);

INSERT INTO books (title, author_name, price, stock, published_at)
VALUES
('PostgreSQL Basics', 'A. Rahman', 450.00, 12, '2024-01-15'),
('Learn SQL', 'S. Ahmed', 350.50, 0, '2023-05-10'),
('Database Design', 'M. Hasan', 700.00, 5, '2025-02-20');
```

আপনার table/column আলাদা হলে query-তে নিজের schema অনুযায়ী নাম পরিবর্তন
করবেন।

------------------------------------------------------------------------

# NOT Operator

## 1. NOT কী?

`NOT` একটি logical operator। এটি Boolean condition-এর ফল উল্টে দেয়।

  Condition   NOT condition
  ----------- ---------------
  TRUE        FALSE
  FALSE       TRUE
  UNKNOWN     UNKNOWN

Syntax:

``` sql
SELECT columns
FROM table_name
WHERE NOT condition;
```

উদাহরণ:

``` sql
SELECT *
FROM students
WHERE NOT age = 20;
```

সাধারণ non-NULL age-এর ক্ষেত্রে এর সমতুল্য:

``` sql
SELECT *
FROM students
WHERE age <> 20;
```

`<>` এবং `!=`---দুটিই not equal বোঝায়। SQL standard-এ `<>` বেশি প্রচলিত।

## 2. NOT BETWEEN

`BETWEEN` inclusive---অর্থাৎ দুই প্রান্তের value-ও অন্তর্ভুক্ত করে।

``` sql
SELECT *
FROM students
WHERE age BETWEEN 18 AND 25;
```

বিপরীত condition:

``` sql
SELECT *
FROM students
WHERE age NOT BETWEEN 18 AND 25;
```

অথবা:

``` sql
SELECT *
FROM students
WHERE NOT (age BETWEEN 18 AND 25);
```

এটি 18-এর কম অথবা 25-এর বেশি age দেখায়। তবে `age` NULL হলে row-টি ফলাফলে
আসবে না, কারণ condition UNKNOWN হয়।

## 3. NOT IN

একাধিক নির্দিষ্ট value বাদ দিতে:

``` sql
SELECT *
FROM students
WHERE country NOT IN ('Bangladesh', 'India', 'Nepal');
```

### NOT IN এবং NULL-এর সতর্কতা

এমন query এড়িয়ে চলুন:

``` sql
SELECT *
FROM students
WHERE country NOT IN ('Bangladesh', NULL);
```

তালিকায় NULL থাকলে `NOT IN`-এর ফল UNKNOWN হয়ে যেতে পারে। NULL country-সহ
row রাখতে চাইলে:

``` sql
SELECT *
FROM students
WHERE country NOT IN ('Bangladesh', 'India')
   OR country IS NULL;
```

## 4. NOT LIKE এবং NOT ILIKE

Pattern-এর সঙ্গে মেলে না এমন text খুঁজতে:

``` sql
-- A দিয়ে শুরু নয়
SELECT * FROM students
WHERE f_name NOT LIKE 'A%';

-- Case-insensitive: a দিয়ে শুরু নয়
SELECT * FROM students
WHERE f_name NOT ILIKE 'a%';

-- নামের মধ্যে rah নেই
SELECT * FROM students
WHERE f_name NOT ILIKE '%rah%';
```

`LIKE` case-sensitive; PostgreSQL-এর `ILIKE` case-insensitive pattern
matching করে।

## 5. IS NOT NULL

NULL পরীক্ষা করতে `= NULL` বা `!= NULL` ব্যবহার করবেন না।

ভুল:

``` sql
WHERE country != NULL;
```

সঠিক:

``` sql
SELECT *
FROM students
WHERE country IS NOT NULL;
```

NULL value খুঁজতে:

``` sql
SELECT *
FROM students
WHERE country IS NULL;
```

## 6. NOT এবং NULL: Three-Valued Logic

SQL-এ condition-এর ফল তিন রকম হতে পারে: TRUE, FALSE, UNKNOWN। NULL-এর
সঙ্গে সাধারণ comparison করলে UNKNOWN হয়।

``` sql
SELECT NULL = 10;        -- UNKNOWN (client-এ NULL হিসেবে দেখা যায়)
SELECT NULL <> 10;       -- UNKNOWN
SELECT NOT (NULL = 10);  -- UNKNOWN
```

`WHERE` শুধু TRUE হওয়া row রাখে। FALSE এবং UNKNOWN---দুটিই বাদ পড়ে।

উদাহরণ:

``` sql
SELECT *
FROM students
WHERE NOT country = 'Bangladesh';
```

এটি Bangladesh নয় এমন non-NULL country দেখাবে, কিন্তু NULL country দেখাবে
না।

NULL-সহ Bangladesh বাদ দিতে:

``` sql
SELECT *
FROM students
WHERE country <> 'Bangladesh'
   OR country IS NULL;
```

## 7. NOT EXISTS

Related table-এ matching row নেই---এমন record খুঁজতে `NOT EXISTS` খুব কাজে
লাগে।

``` sql
CREATE TABLE enrollments (
    id SERIAL PRIMARY KEY,
    student_id INTEGER REFERENCES students(id),
    course_name VARCHAR(100)
);
```

যেসব student-এর কোনো enrollment নেই:

``` sql
SELECT s.*
FROM students AS s
WHERE NOT EXISTS (
    SELECT 1
    FROM enrollments AS e
    WHERE e.student_id = s.id
);
```

এটি correlated subquery: বাইরের প্রতিটি student-এর জন্য enrollment আছে কি
না পরীক্ষা করে।

`NOT IN`-এর subquery-তে NULL আসার সম্ভাবনা থাকলে `NOT EXISTS` সাধারণত
নিরাপদ বিকল্প।

## 8. IS DISTINCT FROM

PostgreSQL-এর `IS DISTINCT FROM` NULL-safe comparison করে।

``` sql
SELECT *
FROM students
WHERE country IS DISTINCT FROM 'Bangladesh';
```

এটি Bangladesh নয় এমন value এবং NULL---দুটিই অন্তর্ভুক্ত করে।

বিপরীত:

``` sql
WHERE country IS NOT DISTINCT FROM 'Bangladesh';
```

## 9. Operator Precedence ও Parentheses

জটিল condition-এ parentheses ব্যবহার করুন:

``` sql
SELECT *
FROM students
WHERE age >= 18
  AND (country = 'Bangladesh' OR country = 'India');
```

আরেকটি উদাহরণ:

``` sql
SELECT *
FROM students
WHERE NOT (age < 18 OR country = 'Bangladesh');
```

Parentheses query-র business logic পরিষ্কার করে এবং ভুল বোঝার ঝুঁকি কমায়।

------------------------------------------------------------------------

# Scalar Function কী?

Scalar function প্রতিটি input row-এর জন্য একটি করে value তৈরি করে। এটি
text পরিবর্তন, হিসাব, date extraction বা NULL handling-এ ব্যবহৃত হয়।

``` sql
SELECT
    f_name,
    UPPER(f_name) AS uppercase_name
FROM students;
```

প্রতিটি student-এর জন্য uppercase নাম পাওয়া যাবে।

## Scalar বনাম Aggregate Function

  Scalar                           Aggregate
  -------------------------------- -----------------------------
  প্রতি row-এর জন্য result           একাধিক row একত্র করে summary
  `UPPER(name)`                    `COUNT(*)`
  `ROUND(price, 2)`                `AVG(price)`
  `LENGTH(title)`                  `SUM(stock)`
  `COALESCE(country, 'Unknown')`   `MAX(age)`

Scalar function query result তৈরি করে; নিজে থেকে table-এর stored data
পরিবর্তন করে না। Stored data পরিবর্তনের জন্য `UPDATE` প্রয়োজন।

------------------------------------------------------------------------

# String Functions

## UPPER() এবং LOWER()

``` sql
SELECT UPPER(f_name) AS name_upper
FROM students;

SELECT LOWER(email) AS email_lower
FROM students;
```

`UPPER()` uppercase এবং `LOWER()` lowercase করে।

## INITCAP()

প্রতিটি শব্দের প্রথম অক্ষর uppercase করে:

``` sql
SELECT INITCAP('postgresql database engineering');
-- PostgreSQL Database Engineering
```

এটি সাধারণ capitalization করে; সব ব্যক্তিনামের বিশেষ বানান বা ভাষাভিত্তিক
নিয়ম জানে না।

## LENGTH() এবং OCTET_LENGTH()

``` sql
SELECT
    f_name,
    LENGTH(f_name) AS character_count,
    OCTET_LENGTH(f_name) AS byte_count
FROM students;
```

`LENGTH(text)` character count দেয়। `OCTET_LENGTH(text)` byte count দেয়।
UTF-8 text-এ দুই সংখ্যা আলাদা হতে পারে।

## CONCAT() এবং CONCAT_WS()

``` sql
SELECT CONCAT(f_name, ' ', l_name) AS full_name
FROM students;

SELECT CONCAT_WS(' ', f_name, l_name) AS full_name
FROM students;
```

`CONCAT()` NULL argument-কে empty string-এর মতো উপেক্ষা করে।
`CONCAT_WS()` প্রথম argument-কে separator ধরে এবং পরের NULL argument-গুলো
বাদ দেয়।

## String concatenation operator `||`

``` sql
SELECT f_name || ' ' || l_name AS full_name
FROM students;
```

`||`-এর কোনো operand NULL হলে পুরো expression সাধারণত NULL হয়। NULL-safe
concatenation দরকার হলে `CONCAT()` বা `CONCAT_WS()` ব্যবহার বিবেচনা করুন।

## TRIM(), LTRIM(), RTRIM()

``` sql
SELECT TRIM('   PostgreSQL   ');
SELECT LTRIM('   PostgreSQL');
SELECT RTRIM('PostgreSQL   ');
```

নির্দিষ্ট character সরানো:

``` sql
SELECT TRIM(BOTH '-' FROM '---SQL---');
```

User input clean করতে কাজে লাগে।

## REPLACE()

``` sql
SELECT REPLACE('Learn MySQL', 'MySQL', 'PostgreSQL');
```

Column-এর ওপর:

``` sql
SELECT REPLACE(email, 'example.com', 'company.com')
FROM students;
```

এটি শুধু result বদলায়, stored email নয়।

## SUBSTRING()

``` sql
SELECT SUBSTRING('PostgreSQL' FROM 1 FOR 4);
-- Post

SELECT SUBSTRING('PostgreSQL', 1, 4);
-- Post
```

## LEFT() এবং RIGHT()

``` sql
SELECT LEFT(f_name, 3) AS first_three
FROM students;

SELECT RIGHT(email, 10) AS email_suffix
FROM students;
```

## POSITION()

কোনো substring-এর অবস্থান বের করে। Position 1 থেকে শুরু হয়; না পেলে 0 দেয়।

``` sql
SELECT POSITION('SQL' IN 'PostgreSQL');
-- 7
```

## SPLIT_PART()

Separator দিয়ে ভাগ করে নির্দিষ্ট অংশ বের করে:

``` sql
SELECT SPLIT_PART('rahim@example.com', '@', 1);
-- rahim

SELECT SPLIT_PART(email, '@', 2) AS email_domain
FROM students
WHERE email IS NOT NULL;
```

## STRING_AGG() --- Aggregate Function

`STRING_AGG()` scalar নয়; একাধিক row-এর text একত্র করে।

``` sql
SELECT
    country,
    STRING_AGG(f_name, ', ') AS student_names
FROM students
GROUP BY country;
```

------------------------------------------------------------------------

# Numeric Functions

## ABS()

Absolute value:

``` sql
SELECT ABS(-25); -- 25
```

## ROUND()

Decimal round করে:

``` sql
SELECT ROUND(12.567::numeric, 2); -- 12.57

SELECT title, ROUND(price, 2) AS formatted_price
FROM books;
```

Currency calculation-এর জন্য `NUMERIC` উপযোগী, কারণ এটি exact decimal
arithmetic দেয়।

## CEIL() / CEILING() এবং FLOOR()

``` sql
SELECT CEIL(12.2);    -- 13
SELECT CEILING(12.2); -- 13
SELECT FLOOR(12.9);   -- 12
```

`CEIL()` এবং `CEILING()` একই কাজ করে।

## MOD()

ভাগশেষ:

``` sql
SELECT MOD(10, 3); -- 1

SELECT *
FROM students
WHERE MOD(age, 2) = 0;
```

দ্বিতীয় query জোড় বয়সের student দেখায়।

## POWER() এবং SQRT()

``` sql
SELECT POWER(2, 3); -- 8
SELECT SQRT(81);    -- 9
```

## GREATEST() এবং LEAST()

``` sql
SELECT GREATEST(10, 25, 7); -- 25
SELECT LEAST(10, 25, 7);    -- 7
```

PostgreSQL-এ এই expressions NULL argument-গুলো সাধারণত উপেক্ষা করে; সব
argument NULL হলে result NULL।

## Division এবং Integer Division

``` sql
SELECT 10 / 2;
SELECT 10 / 3;             -- integer operands: fractional অংশ বাদ
SELECT 10::numeric / 3;    -- decimal result
```

Decimal result দরকার হলে `NUMERIC` cast ব্যবহার করুন।

------------------------------------------------------------------------

# Date and Time Functions

## CURRENT_DATE, CURRENT_TIME, NOW()

``` sql
SELECT CURRENT_DATE;
SELECT CURRENT_TIME;
SELECT NOW();
SELECT CURRENT_TIMESTAMP;
```

`NOW()` এবং `CURRENT_TIMESTAMP` বর্তমান transaction-এর শুরু সময় দেয়। একই
transaction-এর মধ্যে একাধিকবার চালালেও একই timestamp পাওয়া যায়।

## CLOCK_TIMESTAMP()

``` sql
SELECT CLOCK_TIMESTAMP();
```

এটি বাস্তব clock-এর বর্তমান সময় দেয়; একই transaction-এ সময়ের সঙ্গে value
বদলাতে পারে।

## AGE()

দুই date/timestamp-এর মধ্যে calendar interval:

``` sql
SELECT AGE(CURRENT_DATE, DATE '2000-05-10');
```

বয়স বা সময়ের ব্যবধান হিসাব করতে কাজে লাগে। Exact business rule অনুযায়ী
result যাচাই করা উচিত।

## EXTRACT()

Date/time থেকে নির্দিষ্ট অংশ নেয়:

``` sql
SELECT EXTRACT(YEAR FROM CURRENT_DATE);
SELECT EXTRACT(MONTH FROM CURRENT_DATE);
SELECT EXTRACT(DOW FROM CURRENT_DATE);
```

`DOW`-তে Sunday = 0 এবং Saturday = 6।

## DATE_TRUNC()

একটি timestamp-কে নির্দিষ্ট period-এর শুরুতে truncate করে:

``` sql
SELECT DATE_TRUNC('month', NOW());
SELECT DATE_TRUNC('year', NOW());
```

মাসভিত্তিক reporting:

``` sql
SELECT
    DATE_TRUNC('month', created_at) AS month,
    COUNT(*) AS total_students
FROM students
GROUP BY DATE_TRUNC('month', created_at)
ORDER BY month;
```

## INTERVAL

Date/time-এর সঙ্গে সময় যোগ বা বিয়োগ:

``` sql
SELECT NOW() + INTERVAL '7 days';
SELECT CURRENT_DATE - INTERVAL '1 month';
```

গত 7 দিনের student:

``` sql
SELECT *
FROM students
WHERE created_at >= NOW() - INTERVAL '7 days';
```

`DATE`, `TIMESTAMP`, `TIMESTAMPTZ` এবং application timezone-এর পার্থক্য
বুঝে date query লিখুন।

------------------------------------------------------------------------

# NULL-handling Expressions

## COALESCE()

একাধিক expression-এর মধ্যে প্রথম non-NULL value দেয়।

``` sql
SELECT
    f_name,
    COALESCE(country, 'Unknown') AS country_name
FROM students;
```

একাধিক fallback:

``` sql
SELECT COALESCE(NULL, NULL, 'Default Value', 'Other');
```

Stock NULL হলে 0 হিসেবে দেখাতে:

``` sql
SELECT
    title,
    COALESCE(stock, 0) AS available_stock
FROM books;
```

`COALESCE()` query result বদলায়; stored table data update করে না।

## NULLIF()

দুটি value সমান হলে NULL দেয়; সমান না হলে প্রথম value দেয়।

``` sql
SELECT NULLIF(10, 10); -- NULL
SELECT NULLIF(10, 5);  -- 10
```

Division by zero এড়াতে:

``` sql
SELECT total_amount / NULLIF(quantity, 0) AS unit_price
FROM order_summary;
```

quantity শূন্য হলে denominator NULL হয় এবং result NULL
হয়---division-by-zero error নয়।

  Expression         কাজ
  ------------------ ---------------------------
  `COALESCE(a, b)`   a NULL হলে b দেয়
  `NULLIF(a, b)`     a এবং b সমান হলে NULL দেয়

------------------------------------------------------------------------

# Type Conversion

## CAST()

``` sql
SELECT CAST('25' AS INTEGER);
SELECT CAST(12.75 AS NUMERIC(10, 2));
```

## PostgreSQL `::` syntax

``` sql
SELECT '25'::INTEGER;
SELECT '2026-12-10'::DATE;
SELECT 12::TEXT;
```

## CAST এবং ROUND এক নয়

``` sql
SELECT CAST(12.8 AS INTEGER); -- 12
SELECT ROUND(12.8);            -- 13
```

Integer-এ `CAST` decimal অংশ truncate করে---শূন্যের দিকে। `ROUND()`
rounding করে। Negative value-এও `CAST` floor-এর মতো কাজ করে না।

অবৈধ text cast করলে error হবে:

``` sql
SELECT 'abc'::INTEGER; -- error
```

User input validate না করে cast করবেন না।

------------------------------------------------------------------------

# Nested Functions ও Project Examples

একাধিক scalar function nested করা যায়:

``` sql
SELECT
    UPPER(CONCAT(TRIM(f_name), ' ', TRIM(l_name))) AS full_name
FROM students;
```

ধাপে ধাপে: 1. `TRIM()` নামের দুই পাশের whitespace সরায়। 2. `CONCAT()`
first name ও last name যুক্ত করে। 3. `UPPER()` পুরো নাম uppercase করে।

## Student Management System

Bangladesh-এর student বাদ দিয়ে অন্য country-এর student:

``` sql
SELECT *
FROM students
WHERE country IS NOT NULL
  AND country <> 'Bangladesh';
```

NULL country-কে fallback text হিসেবে দেখানো:

``` sql
SELECT
    id,
    CONCAT_WS(' ', f_name, l_name) AS full_name,
    COALESCE(country, 'Not Provided') AS country
FROM students;
```

## Library Management System

Inventory value হিসাব:

``` sql
SELECT
    title,
    price,
    stock,
    ROUND(price * COALESCE(stock, 0), 2) AS total_stock_value
FROM books;
```

যেসব বইয়ের stock শূন্য নয়:

``` sql
SELECT *
FROM books
WHERE stock IS NOT NULL
  AND stock <> 0;
```

## Event Booking System

ধরা যাক `events` table-এ `title`, `price`, `available_seats` আছে:

``` sql
SELECT
    title,
    CASE
        WHEN price = 0 THEN 'Free'
        WHEN price > 0 THEN 'Paid'
        ELSE 'Price Not Set'
    END AS price_type,
    COALESCE(available_seats, 0) AS seats_left
FROM events;
```

`CASE` scalar function নয়; এটি conditional expression, তবে function-এর
সঙ্গে প্রায়ই ব্যবহৃত হয়।

গত 30 দিনের event:

``` sql
SELECT *
FROM events
WHERE event_date >= NOW() - INTERVAL '30 days';
```

------------------------------------------------------------------------

# Performance ও Index

Function ব্যবহার নিজে থেকে খারাপ নয়। তবে indexed column-এর ওপর WHERE
clause-এ function চালালে সাধারণ index ব্যবহার করা কঠিন হতে পারে।

উদাহরণ:

``` sql
SELECT *
FROM students
WHERE LOWER(email) = LOWER('RAHIM@EXAMPLE.COM');
```

`email`-এ সাধারণ index থাকলে expression-টি সেটি সরাসরি ব্যবহার নাও করতে
পারে।

## Expression Index

এই query নিয়মিত চালালে expression index তৈরি করা যায়:

``` sql
CREATE INDEX idx_students_lower_email
ON students (LOWER(email));
```

একই expression-সহ query planner-এর সিদ্ধান্ত ও table statistics অনুযায়ী
index ব্যবহার করতে পারে।

## Date filter-এর index-friendly pattern

``` sql
SELECT *
FROM students
WHERE created_at >= TIMESTAMPTZ '2026-12-01 00:00:00+06'
  AND created_at <  TIMESTAMPTZ '2027-01-01 00:00:00+06';
```

অনেক ক্ষেত্রে এটি নিচের চেয়ে index-friendly:

``` sql
WHERE DATE(created_at) = DATE '2026-12-10';
```

## EXPLAIN

``` sql
EXPLAIN
SELECT *
FROM students
WHERE country = 'Bangladesh';
```

Execution details:

``` sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM students
WHERE country = 'Bangladesh';
```

`EXPLAIN ANALYZE` query বাস্তবে চালায়। UPDATE/DELETE-এর মতো query-তে
ব্যবহার করলে data পরিবর্তিত হতে পারে; প্রয়োজনে transaction-এর মধ্যে পরীক্ষা
করে `ROLLBACK` করুন।

------------------------------------------------------------------------

# Common Mistakes

1.  `country = NULL` নয়, `country IS NULL` ব্যবহার করুন।
2.  `country != NULL` নয়, `country IS NOT NULL` ব্যবহার করুন।
3.  `NOT IN` list বা subquery-তে NULL থাকলে ফল UNKNOWN হতে পারে।
4.  `NOT UNKNOWN` এখনও UNKNOWN।
5.  `ROUND()` এবং integer `CAST()` এক নয়।
6.  `COALESCE()` stored data update করে না।
7.  `LENGTH()` character count দেয়; `OCTET_LENGTH()` byte count দেয়।
8.  `NOW()` transaction start time দেয়; `CLOCK_TIMESTAMP()` wall-clock
    time দেয়।
9.  WHERE clause-এ function প্রয়োগ করলে সাধারণ index ব্যবহার বাধাগ্রস্ত হতে
    পারে।
10. `SELECT UPPER(name)` stored name পরিবর্তন করে না; update করতে
    `UPDATE` লাগবে।

------------------------------------------------------------------------

# Practice Assignment

`students` এবং `books` table ধরে নিজে সমাধান করুন।

## Part A --- NOT Operator

1.  যেসব student-এর age 20 নয়, তাদের দেখান।
2.  যাদের age 18 থেকে 25-এর মধ্যে নয়, তাদের দেখান।
3.  Bangladesh, India এবং Nepal-এর student বাদ দিন।
4.  যাদের first name `A` দিয়ে শুরু হয় না, তাদের দেখান।
5.  যাদের country NULL নয়, তাদের দেখান।
6.  যাদের age 20-এর বেশি নয়, তাদের দেখান।
7.  যেসব student-এর কোনো enrollment নেই, তাদের `NOT EXISTS` দিয়ে খুঁজুন।
8.  Bangladesh ছাড়া অন্য country এবং NULL country---দুই ধরনের row দেখান।

## Part B --- String Functions

1.  সব student-এর `f_name` uppercase করে দেখান।
2.  email lowercase করে দেখান।
3.  `f_name`-এর character length `name_length` alias-এ দেখান।
4.  `f_name` ও `l_name` যুক্ত করে `full_name` দেখান।
5.  `f_name`-এর শুরু ও শেষের whitespace সরিয়ে দেখান।
6.  প্রতিটি first name-এর প্রথম 3টি character দেখান।
7.  email-এর domain বের করুন।
8.  `f_name`-এর মধ্যে `a` কোথায় আছে তা `POSITION()` দিয়ে দেখান।

## Part C --- Numeric Functions

1.  books-এর price দুই decimal-এ দেখান।
2.  `price * stock` হিসাব করে `total_value` দেখান।
3.  age-এর absolute value দেখান।
4.  age জোড় কি না `MOD()` দিয়ে বের করুন।
5.  12.3-এর `CEIL()` এবং `FLOOR()` result দেখান।
6.  2-এর power 5 বের করুন।

## Part D --- Date, NULL এবং Conversion

1.  বর্তমান date ও timestamp দেখান।
2.  `created_at` থেকে year বের করুন।
3.  `created_at`-কে month অনুযায়ী truncate করুন।
4.  NULL country-কে `Unknown` দেখান।
5.  `NULLIF()` দিয়ে zero denominator নিরাপদ করুন।
6.  text `'123'`-কে integer-এ cast করুন।
7.  গত 7 দিনের student record দেখান।

------------------------------------------------------------------------

# সমাধান

## Part A --- NOT Operator

``` sql
-- 1
SELECT * FROM students WHERE age <> 20;

-- 2
SELECT * FROM students WHERE age NOT BETWEEN 18 AND 25;

-- 3
SELECT * FROM students
WHERE country NOT IN ('Bangladesh', 'India', 'Nepal');

-- 4
SELECT * FROM students WHERE f_name NOT ILIKE 'a%';

-- 5
SELECT * FROM students WHERE country IS NOT NULL;

-- 6
SELECT * FROM students WHERE NOT (age > 20);

-- 7
SELECT s.*
FROM students AS s
WHERE NOT EXISTS (
    SELECT 1
    FROM enrollments AS e
    WHERE e.student_id = s.id
);

-- 8
SELECT * FROM students
WHERE country <> 'Bangladesh'
   OR country IS NULL;
```

## Part B --- String Functions

``` sql
-- 1
SELECT UPPER(f_name) FROM students;

-- 2
SELECT LOWER(email) FROM students;

-- 3
SELECT LENGTH(f_name) AS name_length FROM students;

-- 4
SELECT CONCAT_WS(' ', f_name, l_name) AS full_name FROM students;

-- 5
SELECT TRIM(f_name) FROM students;

-- 6
SELECT LEFT(f_name, 3) FROM students;

-- 7
SELECT SPLIT_PART(email, '@', 2) AS email_domain
FROM students
WHERE email IS NOT NULL;

-- 8
SELECT f_name, POSITION('a' IN LOWER(f_name)) AS a_position
FROM students;
```

## Part C --- Numeric Functions

``` sql
-- 1
SELECT title, ROUND(price, 2) FROM books;

-- 2
SELECT title, ROUND(price * stock, 2) AS total_value
FROM books;

-- 3
SELECT age, ABS(age) FROM students;

-- 4
SELECT age, MOD(age, 2) AS remainder FROM students;

-- 5
SELECT CEIL(12.3), FLOOR(12.3);

-- 6
SELECT POWER(2, 5);
```

## Part D --- Date, NULL এবং Conversion

``` sql
-- 1
SELECT CURRENT_DATE, CURRENT_TIMESTAMP;

-- 2
SELECT EXTRACT(YEAR FROM created_at) AS created_year
FROM students;

-- 3
SELECT DATE_TRUNC('month', created_at) AS created_month
FROM students;

-- 4
SELECT COALESCE(country, 'Unknown') AS country
FROM students;

-- 5
SELECT 100::numeric / NULLIF(0, 0) AS safe_result;

-- 6
SELECT CAST('123' AS INTEGER);

-- 7
SELECT *
FROM students
WHERE created_at >= NOW() - INTERVAL '7 days';
```

**নোট:** Assignment-এর query-গুলো sample schema অনুযায়ী। আপনার database-এ
`enrollments`, `created_at` বা অন্য column না থাকলে সংশ্লিষ্ট schema আগে
তৈরি/মিলিয়ে নিন।

------------------------------------------------------------------------

# Quick Cheat Sheet

  কাজ                    Syntax
  ---------------------- ----------------------------------------
  NOT condition          `WHERE NOT condition`
  Not equal              `<>`
  Range-এর বাইরে         `NOT BETWEEN a AND b`
  List-এর বাইরে          `NOT IN (...)`
  Pattern মেলে না        `NOT LIKE 'A%'`
  NULL নয়                `IS NOT NULL`
  NULL-safe difference   `IS DISTINCT FROM value`
  Uppercase              `UPPER(text)`
  Lowercase              `LOWER(text)`
  Character count        `LENGTH(text)`
  Join text              `CONCAT(a, b)`
  Join with separator    `CONCAT_WS(' ', a, b)`
  Trim whitespace        `TRIM(text)`
  Replace text           `REPLACE(text, old, new)`
  Text-এর অংশ            `SUBSTRING(text FROM start FOR count)`
  Round                  `ROUND(number, decimals)`
  Absolute               `ABS(number)`
  Current date           `CURRENT_DATE`
  Current timestamp      `NOW()`
  Date part              `EXTRACT(part FROM date)`
  Period start           `DATE_TRUNC('month', date)`
  NULL fallback          `COALESCE(a, b)`
  Equal হলে NULL         `NULLIF(a, b)`
  Type conversion        `CAST(value AS type)` / `value::type`

------------------------------------------------------------------------

## শেষ কথা

SQL শেখার সময় শুধু function-এর নাম মুখস্থ করবেন না। প্রতিটি function সম্পর্কে
তিনটি প্রশ্ন করুন:

1.  এটি কোন input নেয়?
2.  কী output দেয়---বিশেষ করে NULL থাকলে কী হয়?
3.  বাস্তব application query-তে কোথায় ব্যবহার হবে এবং performance-এ কী
    প্রভাব ফেলতে পারে?

প্রথমে Practice Assignment নিজে সমাধান করুন, তারপর sample data দিয়ে query
চালিয়ে result যাচাই করুন।
