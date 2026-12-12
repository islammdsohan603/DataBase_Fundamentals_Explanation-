# PostgreSQL Real-World Practice Assignment

## Online Bookstore Database --- Beginner to Intermediate

এই Assignment-টি PostgreSQL-এ এখন পর্যন্ত শেখা বিষয়গুলো একসঙ্গে অনুশীলনের জন্য
তৈরি। একটি বাস্তব Online Bookstore-এর Database তৈরি, পরিচালনা এবং
Business Report প্রস্তুত করবে।

**Level:** Beginner → Intermediate\
**Database:** PostgreSQL\
**Project:** Online Bookstore

## Project Scenario

তুমি একটি Online Bookstore-এর Database Engineer। Customer নিবন্ধন করবে,
বইয়ের তথ্য ও Stock সংরক্ষিত থাকবে, Customer Order করবে এবং Management
বিভিন্ন Report দেখবে।

Database-এ থাকবে: - Customer information - Book information, price এবং
stock - Customer orders - প্রতিটি Order-এর একাধিক Book - Quantity, Unit
Price এবং Total Amount - Data integrity constraints - Business reports

## Database Design

চারটি Table তৈরি করবে:

1.  `customers`
2.  `books`
3.  `orders`
4.  `order_items`

```text
customers (1) ---- (many) orders
orders (1) -------- (many) order_items
books (1) --------- (many) order_items
```

`order_items` হলো `orders` এবং `books`-এর Junction Table। একটি Order-এ
একাধিক Book থাকতে পারে এবং একই Book অনেক Order-এ থাকতে পারে।

---

# Mission 1 --- Database & Table Creation

প্রথমে `online_bookstore` নামে Database তৈরি করো। এরপর চারটি Table তৈরি
করো।

### Task 1: customers

Column Data Type Constraint

---

customer_id INTEGER PRIMARY KEY
first_name VARCHAR(50) NOT NULL
last_name VARCHAR(50) NOT NULL
email VARCHAR(100) UNIQUE, NOT NULL
city VARCHAR(50) Optional
country VARCHAR(50) Optional
registration_date DATE DEFAULT CURRENT_DATE

### Task 2: books

Column Data Type Constraint

---

book_id INTEGER PRIMARY KEY
title VARCHAR(200) NOT NULL
author VARCHAR(100) NOT NULL
genre VARCHAR(50) Optional
price NUMERIC(10,2) CHECK price \>= 0
publication_year INTEGER Optional
stock_quantity INTEGER CHECK stock_quantity \>= 0

### Task 3: orders

Column Data Type Constraint

---

order_id INTEGER PRIMARY KEY
customer_id INTEGER FOREIGN KEY
order_date DATE DEFAULT CURRENT_DATE
status VARCHAR(20) DEFAULT 'pending'
total_amount NUMERIC(10,2) CHECK total_amount \>= 0

Status-এর অনুমোদিত Value: `pending`, `confirmed`, `shipped`, `delivered`,
`cancelled`। `CHECK` Constraint দিয়ে এগুলো সীমাবদ্ধ করবে।

### Task 4: order_items

Column Data Type Constraint

---

order_item_id INTEGER PRIMARY KEY
order_id INTEGER FOREIGN KEY
book_id INTEGER FOREIGN KEY
quantity INTEGER CHECK quantity \> 0
unit_price NUMERIC(10,2) CHECK unit_price \>= 0

**অতিরিক্ত শর্ত:** - প্রতিটি Table-এর Primary Key তৈরি করবে। - Foreign Key
দিয়ে Relationship তৈরি করবে। - প্রয়োজন অনুযায়ী `NOT NULL`, `UNIQUE`,
`CHECK` ব্যবহার করবে। - ID auto-generate করতে চাইলে PostgreSQL `IDENTITY`
ব্যবহার করতে পারো। - একই Order-এ একই Book একাধিকবার যোগ হওয়া আটকাতে
`UNIQUE(order_id, book_id)` তৈরি করবে।

# Mission 2 --- Insert Realistic Data

1.  কমপক্ষে ১০ জন Customer Insert করবে।
2.  কমপক্ষে ১৫টি Book Insert করবে।
3.  কমপক্ষে ৮টি Order Insert করবে।
4.  কমপক্ষে ১৫টি Order Item Insert করবে।
5.  কিছু Customer-এর Country একই রাখবে।
6.  কিছু বইয়ের Stock কম রাখবে।
7.  কিছু বইয়ের Price একই রাখবে।
8.  Order-এর Status আলাদা আলাদা রাখবে।

**মনে রাখবে:** আগে Parent Table (`customers`, `books`), তারপর Child
Table (`orders`), সবশেষে `order_items`-এ Data Insert করবে।

# Mission 3 --- SELECT, WHERE & ORDER BY

Task Business Problem

---

1 সব Customer-এর তথ্য দেখাও।
2 শুধু Customer-এর নাম, Email ও Country দেখাও।
3 বাংলাদেশের সব Customer খুঁজে বের করো।
4 ৫০০ টাকার বেশি দামের বই দেখাও।
5 Stock ১০-এর কম এমন বই দেখাও।
6 ২০২০ থেকে ২০২৫ সালের মধ্যে প্রকাশিত বই দেখাও।
7 ৩০০ থেকে ৮০০ টাকার মধ্যে বই খুঁজে বের করো।
8 `pending` Status-এর Order দেখাও।
9 Price অনুযায়ী বই High to Low সাজাও।
10 Registration Date অনুযায়ী নতুন থেকে পুরোনো Customer সাজাও।

**Concepts:** `SELECT`, `FROM`, `WHERE`, `DISTINCT`, `ORDER BY`, `ASC`,
`DESC`, `BETWEEN`, `IN`, `AND`, `OR`।

# Mission 4 --- LIKE, ILIKE & NOT

Task Business Problem

---

1 First Name `A` দিয়ে শুরু এমন Customer খুঁজে বের করো।
2 Email `.com` দিয়ে শেষ এমন Customer দেখাও।
3 Title-এ `Database` আছে এমন Book খুঁজে বের করো।
4 Author-এর নাম `S` দিয়ে শুরু এমন Book দেখাও।
5 বাংলাদেশে থাকে না এমন Customer দেখাও।
6 Price ২০০ থেকে ৫০০ টাকার মধ্যে নয় এমন Book দেখাও।
7 Cancelled নয় এমন Order দেখাও।
8 City দেওয়া নেই এমন Customer খুঁজে বের করো।

**Concepts:** `LIKE`, `ILIKE`, `%`, `_`, `NOT`, `NOT BETWEEN`, `NOT IN`,
`IS NULL`, `IS NOT NULL`।

সতর্কতা: `NOT IN`-এর তালিকায় `NULL` থাকলে ফলাফল অপ্রত্যাশিত হতে পারে। NULL
পরীক্ষা করতে `IS NULL` / `IS NOT NULL` ব্যবহার করবে।

# Mission 5 --- SQL Scalar Functions

Task Business Problem

---

1 Customer-এর First Name Uppercase করে দেখাও।
2 Book Title-এর প্রতিটি শব্দ Capitalize করে দেখাও।
3 Customer-এর Full Name তৈরি করো।
4 প্রতিটি Book Title-এর Length বের করো।
5 Book Price-এ ১০% Discount দিলে কত হবে দেখাও।
6 Price-এর সঙ্গে ১৫% VAT যোগ করে দেখাও।
7 Price দুই Decimal Place-এ Round করো।
8 Registration Date থেকে বছর বের করো।
9 City NULL হলে `Unknown` দেখাও।
10 `NULLIF` দিয়ে Division by Zero এড়ানোর Query লেখো।

**Concepts:** - String: `UPPER`, `LOWER`, `INITCAP`, `LENGTH`, `CONCAT`,
`CONCAT_WS`, `TRIM`, `REPLACE`, `SUBSTRING` - Numeric: `ROUND`, `CEIL`,
`FLOOR`, `ABS`, `MOD`, `GREATEST`, `LEAST` - Date/Time: `CURRENT_DATE`,
`CURRENT_TIMESTAMP`, `EXTRACT`, `DATE_TRUNC`, `AGE` - NULL and casting:
`COALESCE`, `NULLIF`, `CAST`, `::`

# Mission 6 --- ALTER TABLE & Constraints

1.  `customers`-এ `phone` Column যোগ করো।
2.  `books`-এ `description` Column যোগ করো।
3.  `phone`-এর Data Type পরিবর্তন করো।
4.  `books.genre`-এর নাম `category` করো।
5.  `books.price`-এ Default Value ১০০ সেট করো।
6.  `price` থেকে Default Value সরাও।
7.  `customers`-এর একটি Constraint-এর নাম পরিবর্তন করো।
8.  Publication Year-এর জন্য উপযুক্ত CHECK Constraint তৈরি করো।
9.  `order_items`-এ Composite UNIQUE Constraint তৈরি করো।
10. `pg_constraint` দিয়ে একটি Table-এর সব Constraint খুঁজে বের করো।

**Concepts:** `ALTER TABLE`, `ADD COLUMN`, `DROP COLUMN`,
`RENAME COLUMN`, `ALTER COLUMN`, `SET DEFAULT`, `DROP DEFAULT`,
`ADD CONSTRAINT`, `DROP CONSTRAINT`, `UNIQUE`, `CHECK`, `NOT NULL`,
`pg_constraint`।

# Mission 7 --- JOIN & Database Relationships

Task Business Problem

---

1 প্রতিটি Order-এর সঙ্গে Customer-এর নাম দেখাও।
2 প্রতিটি Order-এর সঙ্গে Book-এর Title দেখাও।
3 Customer Name, Book Title, Quantity ও Unit Price একসঙ্গে দেখাও।
4 প্রতিটি Order-এর সব Book দেখাও।
5 কখনো Order করেনি এমন Customer খুঁজে বের করো।
6 কখনো বিক্রি হয়নি এমন Book খুঁজে বের করো।
7 প্রতিটি Customer-এর Order History দেখাও।
8 নির্দিষ্ট Order-এর সব Book ও Quantity দেখাও।

**Concepts:** `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`,
`FULL OUTER JOIN`, `ON`, Table Alias।

# Mission 8 --- Aggregate Functions & GROUP BY

Task Business Problem

---

1 মোট Customer সংখ্যা বের করো।
2 মোট Book সংখ্যা বের করো।
3 সব বইয়ের Average Price বের করো।
4 সবচেয়ে দামি Book খুঁজে বের করো।
5 সবচেয়ে কম দামি Book খুঁজে বের করো।
6 প্রতিটি Genre-তে কতটি Book আছে বের করো।
7 প্রতিটি Customer কতটি Order করেছে বের করো।
8 প্রতিটি Order-এর মোট Book Quantity বের করো।
9 প্রতিটি Customer-এর মোট খরচ বের করো।
10 ১০০০ টাকার বেশি খরচ করেছে এমন Customer দেখাও।

**Concepts:** `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `GROUP BY`, `HAVING`।

মনে রাখবে: `WHERE` Group হওয়ার আগে Row filter করে; `HAVING` Group হওয়ার
পরে Group filter করে।

# Mission 9 --- Transactions (COMMIT & ROLLBACK)

একজন Customer নিচের Book কিনতে চায়:

Book Price Available Stock Purchase Quantity

---

Book A 500 10 2
Book B 300 5 1

### তোমার কাজ

1.  নতুন Order তৈরি করবে।
2.  Order-এর Items Insert করবে।
3.  Book A-এর Stock ২ কমাবে।
4.  Book B-এর Stock ১ কমাবে।
5.  Total Amount হিসাব করবে।
6.  সব সফল হলে `COMMIT` করবে।
7.  কোনো সমস্যা হলে `ROLLBACK` করবে।

**Challenge:** Book B-এর Stock পর্যাপ্ত না হলে পুরো Order যেন Database-এ
Save না হয়।

**Concepts:** `BEGIN`, `COMMIT`, `ROLLBACK`।

অতিরিক্ত চিন্তা: একই সময়ে একাধিক Customer শেষ Stock কিনতে চাইলে Race
Condition কীভাবে আটকাবে? পরে `SELECT ... FOR UPDATE` এবং Row Locking
অনুশীলন করতে পারো।

# Final Mission --- Management Reports

1.  Top 5 Most Expensive Books।
2.  Top 5 Best Selling Books।
3.  Top 5 Customers by Total Spending।
4.  প্রতিটি Genre অনুযায়ী Total Books এবং Average Price।
5.  গত ৩০ দিনে Order করেছে এমন Customer।
6.  Stock ৫-এর কম এমন Book।
7.  কখনো Order করেনি এমন Customer।
8.  প্রতিটি Order-এর Customer Name, Total Items এবং Total Amount।
9.  সব Delivered Order-এর মোট Revenue।
10. Cancelled Order বাদ দিয়ে প্রতিটি Customer-এর Purchase History।

---

# Recommended Project Folder Structure

```text
online-bookstore-postgresql/
│
├── README.md
├── 01-database-setup/
│   └── create-database.sql
├── 02-schema/
│   └── create-tables.sql
├── 03-seed-data/
│   └── insert-data.sql
├── 04-basic-queries/
│   └── select-where-order-by.sql
├── 05-pattern-matching/
│   └── like-ilike-not.sql
├── 06-scalar-functions/
│   └── scalar-functions.sql
├── 07-alter-constraints/
│   └── alter-table-constraints.sql
├── 08-joins/
│   └── joins-relationships.sql
├── 09-aggregates/
│   └── aggregate-group-by.sql
├── 10-transactions/
│   └── transactions.sql
└── 11-reports/
    └── management-reports.sql
```

# Assignment Rules

1.  Google বা AI থেকে সরাসরি Query Copy করবে না।
2.  Query লেখার আগে নিজে ভাববে কোন SQL Concept দরকার।
3.  Error হলে Error Message পড়ে Debug করার চেষ্টা করবে।
4.  প্রতিটি Mission-এর SQL আলাদা `.sql` ফাইলে রাখবে।
5.  Query-এর পাশে Comment লিখবে কেন সেটি ব্যবহার করেছ।
6.  Query চালানোর পর Result যাচাই করবে---শুধু Error না হওয়াই সঠিক হওয়ার
    প্রমাণ নয়।
7.  প্রতিটি Mission শেষ হলে নিজের Query Review করবে।

# Completion Checklist

- [ ] Mission 1 --- Database & Table Creation
- [ ] Mission 2 --- Insert Realistic Data
- [ ] Mission 3 --- SELECT, WHERE & ORDER BY
- [ ] Mission 4 --- LIKE, ILIKE & NOT
- [ ] Mission 5 --- Scalar Functions
- [ ] Mission 6 --- ALTER TABLE & Constraints
- [ ] Mission 7 --- JOIN & Relationships
- [ ] Mission 8 --- Aggregate Functions & GROUP BY
- [ ] Mission 9 --- Transactions
- [ ] Final Mission --- Management Reports

# How to Start

সবগুলো Mission একসঙ্গে করার চেষ্টা করবে না।

- প্রথমে Mission 1 ও 2 শেষ করবে।
- তারপর Mission 3 থেকে 8 পর্যন্ত ধাপে ধাপে Query Practice করবে।
- Mission 9-এ Transaction-এর বাস্তব ব্যবহার বুঝবে।
- সবশেষে Final Mission নিজে সমাধান করবে।

**প্রথম কাজ:** শুধু Mission 1 --- Database & Table Creation শুরু করো। নিজের
হাতে চারটি Table তৈরি করে প্রতিটি Column, Data Type, Primary Key, Foreign
Key এবং Constraint যাচাই করো।

**লক্ষ্য:** Assignment শেষ করার পর তুমি একটি ছোট বাস্তব Database Design,
Query, Data Integrity এবং Business Reporting-এর কাজ নিজে করতে পারবে।
