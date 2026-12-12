# PostgreSQL Online Bookstore --- Practice Task Solutions

> **Status:** Completed\
> **Database:** PostgreSQL\
> **Project:** Online Bookstore\
> **Topics:** SELECT, DISTINCT, LIKE, ALTER TABLE, COUNT, AVG, GROUP BY,
> HAVING, IN, AND, String Functions, Aggregate Functions, Date Filtering

------------------------------------------------------------------------

## ERD Draw links

https://drawsql.app/draw?t=d797687b-b26e-43ac-879a-d9ab80d03536&view=1


## 1. Project Overview

এই প্র্যাকটিস টাস্কে একটি Online Bookstore Database ব্যবহার করে ১০টি SQL
problem সমাধান করা হয়েছে। প্রতিটি Query-এর সঙ্গে ব্যাখ্যা দেওয়া হয়েছে---কোন
SQL method ব্যবহার হয়েছে, কেন ব্যবহার হয়েছে এবং সেটি কীভাবে কাজ করে।

### Tables used

-   `customers` --- Customer information
-   `books` --- Book catalogue information
-   `orders` --- Customer order information

### Important schema change

Task 4-এ `customers` Table-এর `first_name` Column-এর নাম পরিবর্তন করে
`customer_first_name` করা হয়েছে। তাই Task 9-এ নতুন নাম
`customer_first_name` ব্যবহার করা হয়েছে।

------------------------------------------------------------------------

## 2. Task-by-Task Solutions

## Task 1 --- Display all books with titles and prices, ordered by price (lowest to highest)

### Correct SQL

``` sql
SELECT
    title,
    price
FROM books
ORDER BY price ASC;
```

### Explanation

-   `SELECT title, price`: শুধু বইয়ের Title ও Price দেখায়।
-   `FROM books`: `books` Table থেকে Data নেয়।
-   `ORDER BY price`: Price অনুযায়ী Result সাজায়।
-   `ASC`: Ascending Order---ছোট থেকে বড়।

**Important:** প্রথম প্রচেষ্টায় `DESC` ব্যবহার করা হয়েছিল। `DESC` বড় থেকে
ছোট সাজায়, তাই প্রশ্নের "lowest to highest" শর্ত পূরণ করতে `ASC` ব্যবহার করতে
হবে।

  Keyword   Meaning                   Example
  --------- ------------------------- ------------
  `ASC`     Ascending: ছোট থেকে বড়    10, 20, 30
  `DESC`    Descending: বড় থেকে ছোট   30, 20, 10

------------------------------------------------------------------------

## Task 2 --- Find all distinct countries where customers are from

### SQL

``` sql
SELECT DISTINCT country
FROM customers;
```

### Explanation

-   `SELECT country`: Country Column নির্বাচন করে।
-   `DISTINCT`: Duplicate Value বাদ দিয়ে Unique Country দেখায়।
-   `FROM customers`: Customer Table থেকে Data নেয়।

একই Country-তে একাধিক Customer থাকলেও Country একবারই Result-এ আসবে।

**Why use `DISTINCT`?**

যখন কোনো Column-এর Unique Value বা Duplicate ছাড়া List প্রয়োজন হয়, তখন
`DISTINCT` ব্যবহার করা হয়।

------------------------------------------------------------------------

## Task 3 --- Find all books whose titles start with "The"

### SQL

``` sql
SELECT *
FROM books
WHERE title LIKE 'The%';
```

### Explanation

-   `SELECT *`: Table-এর সব Column দেখায়।
-   `WHERE`: নির্দিষ্ট শর্ত অনুযায়ী Row Filter করে।
-   `LIKE`: Pattern Matching-এর জন্য ব্যবহৃত হয়।
-   `'The%'`: Title-এর শুরুতে `The` থাকতে হবে; এরপর যেকোনো সংখ্যক Character
    থাকতে পারে।

### LIKE wildcards

  Wildcard   Meaning                    Example
  ---------- -------------------------- ----------
  `%`        Zero বা একাধিক Character   `'The%'`
  `_`        ঠিক একটি Character         `'T_e%'`

**Note:** PostgreSQL-এ `LIKE` Case-Sensitive। Case-Insensitive Pattern
Matching-এর জন্য `ILIKE` ব্যবহার করা যায়।

------------------------------------------------------------------------

## Task 4 --- Rename `first_name` to `customer_first_name`

### SQL

``` sql
ALTER TABLE customers
RENAME COLUMN first_name TO customer_first_name;
```

### Explanation

-   `ALTER TABLE customers`: `customers` Table-এর Structure পরিবর্তন করে।
-   `RENAME COLUMN`: Column-এর নাম পরিবর্তন করে।
-   `first_name`: পুরোনো Column Name।
-   `customer_first_name`: নতুন Column Name।

**Important:** এটি শুধু Column-এর নাম পরিবর্তন করে; Column-এর ভিতরের Data
মুছে ফেলে না।

এই Query সফলভাবে চালানোর পরে পরবর্তী Query-তে পুরোনো `first_name` নয়, নতুন
`customer_first_name` ব্যবহার করতে হবে।

------------------------------------------------------------------------

## Task 5 --- Find all books in the Fantasy genre

### SQL

``` sql
SELECT *
FROM books
WHERE genre = 'Fantasy';
```

### Explanation

-   `SELECT *`: সব Column দেখায়।
-   `WHERE`: Row Filter করে।
-   `genre = 'Fantasy'`: শুধু Fantasy Genre-এর বই নির্বাচন করে।

Text Value-এর জন্য Single Quote ব্যবহার করতে হয়।

------------------------------------------------------------------------

## Task 6 --- Count the total number of orders

### SQL

``` sql
SELECT COUNT(*) AS total_orders
FROM orders;
```

### Explanation

-   `COUNT(*)`: Table-এর মোট Row সংখ্যা গণনা করে।
-   `AS total_orders`: Result Column-এর একটি সহজ নাম বা Alias দেয়।
-   `FROM orders`: `orders` Table থেকে গণনা করে।

**Why `COUNT(*)`?**

এটি Table-এর সব Row গণনা করে। Order Table-এ প্রতিটি Row একটি Order Record
হলে এটি মোট Order Record-এর সংখ্যা দেখাবে।

------------------------------------------------------------------------

## Task 7 --- Find average book price by genre; show only genres with average price greater than \$14

### SQL

``` sql
SELECT
    genre,
    ROUND(AVG(price), 2) AS average_price
FROM books
GROUP BY genre
HAVING AVG(price) > 14;
```

### Explanation

-   `AVG(price)`: Price-এর Average বা গড় বের করে।
-   `GROUP BY genre`: একই Genre-এর বইগুলোকে Group করে।
-   `HAVING AVG(price) > 14`: যেসব Genre-এর Average Price 14-এর বেশি, শুধু
    সেগুলো রাখে।
-   `ROUND(..., 2)`: Average-কে দুই Decimal Place-এ দেখায়।
-   `AS average_price`: Result Column-এর Alias।

### WHERE vs HAVING

  -----------------------------------------------------------------------
  `WHERE`                             `HAVING`
  ----------------------------------- -----------------------------------
  Group তৈরি হওয়ার আগে Row Filter করে Group তৈরি হওয়ার পরে Group Filter
                                      করে

  সাধারণত Row-level condition         Aggregate/group-level condition

  `WHERE price > 14`                  `HAVING AVG(price) > 14`
  -----------------------------------------------------------------------

**Remember:** Aggregate Function-এর Result-এর ওপর শর্ত দিতে সাধারণত
`HAVING` ব্যবহার করা হয়।

------------------------------------------------------------------------

## Task 8 --- Find customers whose emails end with `.com` and who are from USA or UK

### SQL

``` sql
SELECT *
FROM customers
WHERE email LIKE '%.com'
  AND country IN ('USA', 'UK');
```

### Explanation

-   `email LIKE '%.com'`: যেসব Email-এর শেষে `.com` আছে সেগুলো নির্বাচন
    করে।
-   `%`: `.com`-এর আগে যেকোনো Character থাকতে পারে।
-   `country IN ('USA', 'UK')`: Country USA অথবা UK হতে হবে।
-   `AND`: দুইটি শর্তই সত্য হতে হবে।

### IN operator

নিচের দুইটি Condition একই অর্থ প্রকাশ করে:

``` sql
country IN ('USA', 'UK')
```

``` sql
country = 'USA' OR country = 'UK'
```

একাধিক সম্ভাব্য Value-এর মধ্যে মিল খুঁজতে `IN` Query-কে সংক্ষিপ্ত ও পরিষ্কার
করে।

**Note:** `LIKE` Case-Sensitive। Email-এর Case নিয়ে সমস্যা হতে পারে এমন
Data থাকলে PostgreSQL-এর `ILIKE` ব্যবহার করা যায়।

------------------------------------------------------------------------

## Task 9 --- Display full name in uppercase, original email, and city in lowercase for USA or UK customers

### SQL

``` sql
SELECT
    UPPER(CONCAT(customer_first_name, ' ', last_name)) AS full_name,
    email,
    LOWER(city) AS city
FROM customers
WHERE country IN ('USA', 'UK');
```

### Explanation

এই Query-তে একাধিক String Function ব্যবহার করা হয়েছে।

#### `CONCAT()`

``` sql
CONCAT(customer_first_name, ' ', last_name)
```

First Name এবং Last Name-এর মধ্যে একটি Space দিয়ে Full Name তৈরি করে।

উদাহরণ:

``` text
John + Space + Smith = John Smith
```

#### `UPPER()`

``` sql
UPPER(CONCAT(customer_first_name, ' ', last_name))
```

Full Name-এর সব Letter Uppercase করে।

উদাহরণ:

``` text
John Smith → JOHN SMITH
```

#### `LOWER()`

``` sql
LOWER(city)
```

City-এর সব Letter Lowercase করে।

উদাহরণ:

``` text
New York → new york
```

#### `AS`

``` sql
AS full_name
```

Output-এ Column-এর নাম `full_name` হিসেবে দেখায়।

#### `email`

Email Column-এ কোনো Function ব্যবহার করা হয়নি। তাই এটি Original Value
হিসেবেই দেখানো হয়।

#### `WHERE country IN ('USA', 'UK')`

শুধু USA ও UK-এর Customer-দের Result-এ রাখে।

**Important:** `ALTER TABLE` দিয়ে Column Rename করার কারণে এখানে
`customer_first_name` ব্যবহার করা হয়েছে। Rename না করলে `first_name`
ব্যবহার করতে হতো।

------------------------------------------------------------------------

## Task 10 --- Find total revenue, average order amount, maximum and minimum order amount for June 2023

### SQL

``` sql
SELECT
    SUM(total_amount) AS total_revenue,
    ROUND(AVG(total_amount), 2) AS average_order_amount,
    MAX(total_amount) AS max_amount,
    MIN(total_amount) AS min_amount
FROM orders
WHERE order_date >= '2023-06-01'
  AND order_date < '2023-07-01';
```

### Explanation

এই Query June 2023-এ হওয়া Order-গুলোর ওপর Aggregate Calculation করে।

#### Aggregate Functions

  Function   কাজ
  ---------- --------------------------
  `SUM()`    সব Value যোগ করে
  `AVG()`    Average বা গড় বের করে
  `MAX()`    সবচেয়ে বড় Value বের করে
  `MIN()`    সবচেয়ে ছোট Value বের করে

#### Date Filtering

``` sql
WHERE order_date >= '2023-06-01'
  AND order_date < '2023-07-01'
```

এখানে:

-   `>= '2023-06-01'`: ১ জুনসহ পরের তারিখগুলো নির্বাচন করে।
-   `< '2023-07-01'`: ১ জুলাই এবং তার পরের তারিখ বাদ দেয়।
-   `AND`: দুইটি Date Condition-ই পূরণ হতে হবে।

এই পদ্ধতিকে Half-Open Date Range বলা হয়।

**Why use this approach?**

June মাসের সব Date অন্তর্ভুক্ত হয়, কিন্তু July মাসের প্রথম দিন অন্তর্ভুক্ত হয় না।
`DATE` Column-এর পাশাপাশি `TIMESTAMP` Column-এর ক্ষেত্রেও এই পদ্ধতি খুব
উপকারী।

------------------------------------------------------------------------

## 3. Concepts Practiced

এই Assignment-এ নিচের PostgreSQL Concepts অনুশীলন করা হয়েছে।

  Concept               SQL Syntax          Purpose
  --------------------- ------------------- -------------------------
  Data Retrieval        `SELECT`, `FROM`    Table থেকে Data নেওয়া
  Sorting               `ORDER BY`, `ASC`   Result সাজানো
  Unique Values         `DISTINCT`          Duplicate বাদ দেওয়া
  Filtering             `WHERE`             শর্ত অনুযায়ী Row নির্বাচন
  Pattern Matching      `LIKE`, `%`         Text Pattern খোঁজা
  Schema Modification   `ALTER TABLE`       Table Structure পরিবর্তন
  Column Rename         `RENAME COLUMN`     Column-এর নাম পরিবর্তন
  Counting              `COUNT()`           Row গণনা
  Average               `AVG()`             গড় বের করা
  Grouping              `GROUP BY`          একই Value অনুযায়ী Group
  Group Filtering       `HAVING`            Aggregate Result Filter
  Multiple Conditions   `AND`, `IN`         একাধিক শর্ত প্রয়োগ
  String Joining        `CONCAT()`          Text একত্র করা
  Uppercase             `UPPER()`           বড় হাতের অক্ষর
  Lowercase             `LOWER()`           ছোট হাতের অক্ষর
  Rounding              `ROUND()`           Decimal Place নিয়ন্ত্রণ
  Total                 `SUM()`             মোট যোগফল
  Maximum               `MAX()`             সর্বোচ্চ Value
  Minimum               `MIN()`             সর্বনিম্ন Value
  Date Filtering        `>=`, `<`           নির্দিষ্ট Date Range

------------------------------------------------------------------------

## 4. Common Mistakes and Lessons Learned

### Mistake 1 --- Wrong sorting direction

``` sql
ORDER BY price DESC;
```

এটি Highest to Lowest সাজায়।

Lowest to Highest-এর জন্য:

``` sql
ORDER BY price ASC;
```

### Mistake 2 --- Confusing WHERE and HAVING

Aggregate Function-এর Result Filter করতে `HAVING` ব্যবহার করতে হয়।

``` sql
GROUP BY genre
HAVING AVG(price) > 14;
```

### Mistake 3 --- Using the old Column Name after renaming

Rename করার পরে:

``` sql
customer_first_name
```

ব্যবহার করতে হবে, `first_name` নয়।

### Mistake 4 --- Forgetting text quotes

Text Value-এর চারপাশে Single Quote ব্যবহার করতে হবে:

``` sql
WHERE genre = 'Fantasy';
```

### Mistake 5 --- Incorrect date boundaries

পুরো একটি মাসের Data Filter করার জন্য পরবর্তী মাসের প্রথম দিনকে Exclusive
Upper Boundary হিসেবে ব্যবহার করা সুবিধাজনক:

``` sql
WHERE order_date >= '2023-06-01'
  AND order_date < '2023-07-01';
```

------------------------------------------------------------------------

## 5. Recommended Execution Order

এই Assignment-এর Query-গুলো নিচের ক্রমে Execute করা উচিত:

1.  Task 1 --- Book Price Sorting
2.  Task 2 --- Distinct Countries
3.  Task 3 --- Book Title Pattern
4.  Task 4 --- Rename Customer Column
5.  Task 5 --- Fantasy Books
6.  Task 6 --- Count Orders
7.  Task 7 --- Average Price by Genre
8.  Task 8 --- Email and Country Filtering
9.  Task 9 --- Full Name and String Functions
10. Task 10 --- June 2023 Order Report

Task 4 একটি Schema Modification। এটি Execute করার পরে Task 9-এ নতুন
Column Name ব্যবহার করতে হবে।

------------------------------------------------------------------------

## 6. Final Completion Summary

-   [x] Display books by ascending price --- corrected using `ASC`
-   [x] Find distinct customer countries
-   [x] Find books whose titles start with `The`
-   [x] Rename `first_name` to `customer_first_name`
-   [x] Find Fantasy books
-   [x] Count total orders
-   [x] Calculate average price by genre using `GROUP BY` and `HAVING`
-   [x] Filter customers using `LIKE`, `IN`, and `AND`
-   [x] Format customer names and cities using string functions
-   [x] Calculate June 2023 order statistics using aggregate functions
    and date filtering

**Result:** 10 out of 10 tasks completed after correcting the sorting
direction in Task 1.

------------------------------------------------------------------------

## 7. What to Practice Next

এই Assignment-এর পর নিচের বিষয়গুলো নিয়ে আরও Practice করা যেতে পারে:

1.  `INNER JOIN` এবং `LEFT JOIN` দিয়ে Customer, Book ও Order একসঙ্গে
    দেখানো।
2.  `GROUP BY` এবং `HAVING` দিয়ে Customer-wise Spending Report তৈরি।
3.  `CASE` দিয়ে Order Status অনুযায়ী Custom Label তৈরি।
4.  Subquery দিয়ে Average Price-এর চেয়ে বেশি দামের বই খুঁজে বের করা।
5.  `UPDATE` এবং `DELETE` ব্যবহার করে নিরাপদে Data পরিবর্তন ও মুছে ফেলা।
6.  `BEGIN`, `COMMIT`, `ROLLBACK` দিয়ে Transaction Practice।

------------------------------------------------------------------------

**Learning note:** SQL Query মুখস্থ করার চেয়ে প্রতিটি Clause কেন ব্যবহার করা
হয়েছে এবং Database কীভাবে Result তৈরি করে তা বোঝা বেশি গুরুত্বপূর্ণ।
