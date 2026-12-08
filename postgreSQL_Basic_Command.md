# PostgreSQL SQL Fundamentals — Beginner to Intermediate

> PostgreSQL শেখার জন্য বাংলা হাতে-কলমে নোট। এখানে SQL-এর ধারণা, Data Types, Table তৈরি, Constraints, Data Insert, Existing Table পরিবর্তন এবং একটি ছোট Student Management Database তৈরি করা হয়েছে।

এই গাইডের লক্ষ্য শুধু SQL command মুখস্থ করানো নয়; বরং **কেন command ব্যবহার করতে হয়, কীভাবে কাজ করে এবং বাস্তব Backend Project-এ কোথায় কাজে লাগে**—সেটি বোঝানো।

---

## সূচিপত্র

1. [শুরু করার আগে](#1-শুরু-করার-আগে)
2. [SQL ও PostgreSQL কী](#2-sql-ও-postgresql-কী)
3. [Database, Table, Row ও Column](#3-database-table-row-ও-column)
4. [PostgreSQL Data Types](#4-postgresql-data-types)
5. [CREATE TABLE](#5-create-table)
6. [Constraints](#6-constraints)
7. [INSERT দিয়ে Data যোগ করা](#7-insert-দিয়ে-data-যোগ-করা)
8. [আগের Table-এ Column যোগ করা — ALTER TABLE](#8-আগের-table-এ-column-যোগ-করা--alter-table)
9. [Data দেখা, পরিবর্তন ও মুছে ফেলার প্রাথমিক ধারণা](#9-data-দেখা-পরিবর্তন-ও-মুছে-ফেলার-প্রাথমিক-ধারণা)
10. [Practical Project: Student Management Database](#10-practical-project-student-management-database)
11. [Node.js / TypeScript Backend থেকে PostgreSQL ব্যবহার](#11-nodejs--typescript-backend-থেকে-postgresql-ব্যবহার)
12. [Common Mistakes ও Best Practices](#12-common-mistakes-ও-best-practices)
13. [Practice Exercises](#13-practice-exercises)
14. [নিজের শেখা যাচাই](#14-নিজের-শেখা-যাচাই)
15. [Beginner থেকে Intermediate Learning Roadmap](#15-beginner-থেকে-intermediate-learning-roadmap)
16. [Useful References](#16-useful-references)

---

## 1. শুরু করার আগে

এই গাইড অনুসরণ করার জন্য যা লাগবে:

- PostgreSQL ইনস্টল করা।
- Database-এর সঙ্গে কাজ করার জন্য **pgAdmin** অথবা **psql**।
- SQL Query লেখার এবং চালানোর সুযোগ।
- নিয়মিত নিজে Query লিখে পরীক্ষা করার মানসিকতা।

### কোথায় SQL চালাবেন?

**pgAdmin:** Server-এর সঙ্গে Connect করে Database নির্বাচন করুন। এরপর Query Tool খুলে SQL লিখে Execute করুন।

**psql:** Terminal থেকে PostgreSQL-এ Connect করে SQL চালাতে পারবেন। উদাহরণ:

```bash
psql -U postgres
```

নতুন Database তৈরি:

```sql
CREATE DATABASE student_management;
```

`psql`-এ Database-এ Connect:

```sql
\c student_management
```

> `\c` হলো psql-এর meta-command, সাধারণ SQL statement নয়। pgAdmin ব্যবহার করলে Database নির্বাচন করে Query Tool খুলুন।

---

## 2. SQL ও PostgreSQL কী

### SQL কী?

SQL-এর পূর্ণরূপ **Structured Query Language**। Relational Database-এর Data তৈরি, পড়া, পরিবর্তন ও মুছে ফেলার জন্য SQL ব্যবহার করা হয়।

### PostgreSQL কী?

PostgreSQL একটি Open-source Relational Database Management System (RDBMS)। এটি SQL ব্যবহার করে Data সংরক্ষণ ও পরিচালনা করে।

সহজভাবে:

- **SQL** হলো Database-এর সঙ্গে কথা বলার Language।
- **PostgreSQL** হলো সেই Database Management System, যেখানে Data রাখা ও পরিচালনা করা হয়।

### SQL দিয়ে সাধারণত কী করা হয়?

| Command | কাজ | উদাহরণ |
|---|---|---|
| `CREATE` | Database Object তৈরি | `CREATE TABLE` |
| `INSERT` | নতুন Data যোগ | `INSERT INTO` |
| `SELECT` | Data দেখা | `SELECT * FROM students` |
| `UPDATE` | Data পরিবর্তন | `UPDATE students SET age = 22` |
| `DELETE` | নির্দিষ্ট Row মুছে ফেলা | `DELETE FROM students WHERE id = 1` |
| `ALTER` | Table-এর Structure পরিবর্তন | `ALTER TABLE ... ADD COLUMN` |
| `DROP` | Database Object মুছে ফেলা | `DROP TABLE students` |

---

## 3. Database, Table, Row ও Column

Relational Database-এ Table-এর মাধ্যমে সাধারণত Data সংরক্ষণ করা হয়।

ধরুন, `students` নামে একটি Table আছে:

| id | username | email | age |
|---:|---|---|---:|
| 1 | md.sohan | sohan@example.com | 19 |
| 2 | rahim | rahim@example.com | 22 |
| 3 | karim | karim@example.com | 25 |

এখানে:

- **Database:** সম্পর্কিত Table ও অন্যান্য Database Object-এর সংগ্রহ।
- **Table:** নির্দিষ্ট ধরনের Data রাখার Structure; যেমন `students`।
- **Column:** প্রতিটি Record-এ কী কী তথ্য থাকবে তা নির্ধারণ করে; যেমন `email`, `age`।
- **Row / Record:** একজন Student-এর সম্পূর্ণ তথ্য।

মনে রাখুন: Column বলে *কোন ধরনের তথ্য রাখা হবে*, আর Row বলে *একটি Record-এর সেই তথ্যগুলো কী*।

---

## 4. PostgreSQL Data Types

Data Type নির্ধারণ করে একটি Column-এ কী ধরনের Value রাখা যাবে। শুরুতেই সঠিক Data Type বেছে নেওয়া জরুরি।

### 4.1 Numeric Types

| Data Type | ব্যবহার | উদাহরণ |
|---|---|---|
| `SMALLINT` | ছোট পূর্ণসংখ্যা | `19` |
| `INTEGER` / `INT` | সাধারণ পূর্ণসংখ্যা | `2500` |
| `BIGINT` | বড় পূর্ণসংখ্যা | `9876543210` |
| `NUMERIC(p,s)` / `DECIMAL(p,s)` | নির্ভুল Decimal | `1250.50` |
| `REAL` | আনুমানিক Floating-point | `3.14` |
| `DOUBLE PRECISION` | অধিক Precision-এর আনুমানিক Floating-point | `123.456` |

উদাহরণ:

```sql
CREATE TABLE products (
    id INTEGER,
    name VARCHAR(100),
    price NUMERIC(10, 2),
    stock INTEGER
);
```

`NUMERIC(10, 2)`-এর অর্থ:

- `10` = Decimal-এর দুই পাশ মিলিয়ে সর্বোচ্চ মোট ১০টি Digit।
- `2` = Decimal Point-এর পরে সর্বোচ্চ ২টি Digit।
- তাই `12345678.90` গ্রহণযোগ্য, কিন্তু `123456789.90` নয়।

**টাকা-পয়সার মতো নির্ভুল হিসাবের জন্য `NUMERIC` / `DECIMAL` সাধারণত উপযুক্ত।** `REAL` এবং `DOUBLE PRECISION` আনুমানিক Floating-point হিসাব করে।

### 4.2 Character / String Types

| Data Type | ব্যবহার |
|---|---|
| `CHAR(n)` | নির্দিষ্ট দৈর্ঘ্যের Character; কম হলে Space দিয়ে পূরণ হয় |
| `VARCHAR(n)` | সর্বোচ্চ নির্দিষ্ট দৈর্ঘ্যের Text |
| `TEXT` | নির্দিষ্ট Column Length না বেঁধে Text |

উদাহরণ:

```sql
CREATE TABLE user_profiles (
    username VARCHAR(50),
    email VARCHAR(150),
    bio TEXT
);
```

- `username VARCHAR(50)` সর্বোচ্চ ৫০ Character রাখবে।
- `email VARCHAR(150)` সর্বোচ্চ ১৫০ Character রাখবে।
- `bio TEXT` দীর্ঘ Text রাখার জন্য ব্যবহার করা যায়।

PostgreSQL-এ সাধারণ ব্যবহারে `VARCHAR(n)` ও `TEXT`-এর মধ্যে উল্লেখযোগ্য Performance পার্থক্য নেই। দৈর্ঘ্যের নিয়ম দরকার হলে `VARCHAR(n)` ব্যবহার করুন; না হলে `TEXT`-ও ভালো পছন্দ।

### 4.3 Boolean Type

`BOOLEAN`-এ `TRUE`, `FALSE` অথবা `NULL` থাকতে পারে (Column যদি NULL অনুমোদন করে)।

```sql
CREATE TABLE user_status (
    username VARCHAR(50),
    is_active BOOLEAN DEFAULT TRUE
);
```

```sql
INSERT INTO user_status (username, is_active)
VALUES ('sohan', TRUE);
```

মনে রাখুন: `NULL` মানে `FALSE` নয়। `NULL` মানে Value অনুপস্থিত বা অজানা।

### 4.4 Date and Time Types

| Data Type | ব্যবহার | উদাহরণ |
|---|---|---|
| `DATE` | শুধু তারিখ | `'2026-12-08'` |
| `TIME` | শুধু সময় | `'10:30:00'` |
| `TIMESTAMP` | তারিখ ও সময়, Time Zone ছাড়া | `'2026-12-08 10:30:00'` |
| `TIMESTAMPTZ` | Time Zone-aware Timestamp | `CURRENT_TIMESTAMP` |
| `INTERVAL` | সময়ের ব্যবধান | `INTERVAL '2 days'` |

উদাহরণ:

```sql
CREATE TABLE events (
    title VARCHAR(100) NOT NULL,
    event_date DATE,
    start_time TIME,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);
```

Application-এ বিভিন্ন Time Zone থেকে Event বা Timestamp পরিচালনা করতে হলে `TIMESTAMPTZ` বেশ কার্যকর। PostgreSQL Timestamp-কে internally UTC-তে পরিচালনা করে এবং Session Time Zone অনুযায়ী দেখায়।

### 4.5 আরও কিছু দরকারি Type

| Data Type | ব্যবহার |
|---|---|
| `UUID` | Globally unique identifier |
| `JSON` | JSON data সংরক্ষণ |
| `JSONB` | JSON data-এর binary representation; query/index করার সুবিধা আছে |
| `BYTEA` | Binary data |
| `INTEGER[]` ইত্যাদি | Array data |

JSONB-এর উদাহরণ:

```sql
CREATE TABLE user_settings (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    preferences JSONB
);
```

```sql
INSERT INTO user_settings (preferences)
VALUES ('{"theme": "dark", "language": "bn"}');
```

> সব Data JSONB-তে রাখবেন না। Data-এর Structure, Query Pattern এবং Relationship বিবেচনা করে Table ও Column Design করুন।

---

## 5. CREATE TABLE

নতুন Table তৈরি করতে `CREATE TABLE` ব্যবহার করা হয়।

```sql
CREATE TABLE students (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL,
    age INTEGER
);
```

এখানে:

- `students` = Table-এর নাম।
- `id`, `username`, `email`, `age` = Column-এর নাম।
- `INTEGER`, `VARCHAR(50)` ইত্যাদি = Data Type।
- `PRIMARY KEY`, `NOT NULL` = Constraint।

### `SERIAL` ও `IDENTITY`

Beginner Tutorial-এ প্রায়ই এমন দেখা যায়:

```sql
id SERIAL PRIMARY KEY
```

`SERIAL` PostgreSQL-এর প্রচলিত shorthand, যা auto-incrementing integer ID তৈরি করে। নতুন Schema-তে SQL Standard-এর কাছাকাছি Identity Column ব্যবহার করা ভালো:

```sql
id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY
```

দুটিই স্বয়ংক্রিয় ID তৈরির কাজে ব্যবহার করা যায়। এই গাইডে নতুন উদাহরণে `IDENTITY` ব্যবহার করা হয়েছে; `SERIAL`-ও বুঝে রাখুন, কারণ পুরোনো Project-এ এটি দেখতে পাবেন।

---

## 6. Constraints

Constraint হলো Database-এর Data সঠিক ও নির্ভরযোগ্য রাখার Rule। Backend Validation-এর পাশাপাশি Database Level-এও গুরুত্বপূর্ণ Rule রাখা উচিত।

এই গাইডে ছয়টি মূল Constraint শেখা হবে:

1. `PRIMARY KEY`
2. `FOREIGN KEY`
3. `NOT NULL`
4. `UNIQUE`
5. `CHECK`
6. `DEFAULT`

### 6.1 PRIMARY KEY

একটি Table-এর প্রতিটি Row-কে আলাদাভাবে শনাক্ত করে। Primary Key-এর Value Duplicate বা NULL হতে পারে না। একটি Table-এ একটি Primary Key Constraint থাকে; সেটি একাধিক Column মিলিয়েও তৈরি হতে পারে (Composite Primary Key)।

```sql
CREATE TABLE students (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    username VARCHAR(50) NOT NULL
);
```

এখানে PostgreSQL প্রতিটি Student-এর জন্য আলাদা `id` তৈরি করবে।

### 6.2 NOT NULL

কোনো Column-এ NULL Value রাখা যাবে না—এটি নিশ্চিত করে।

```sql
CREATE TABLE users (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    username VARCHAR(50) NOT NULL
);
```

নিচের Query ব্যর্থ হবে, কারণ `username` দেওয়া হয়নি:

```sql
INSERT INTO users DEFAULT VALUES;
```

**Empty String আর NULL এক নয়।** `''` একটি String Value; `NULL` হলো অনুপস্থিত/অজানা Value। তাই `NOT NULL` থাকলেও Empty String আটকায় না। Empty String আটকাতে প্রয়োজন হলে আলাদা `CHECK` দিন:

```sql
username VARCHAR(50) NOT NULL CHECK (BTRIM(username) <> '')
```

### 6.3 UNIQUE

একটি Column বা Column Combination-এ Duplicate Value আটকায়।

```sql
CREATE TABLE users (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email VARCHAR(150) UNIQUE NOT NULL
);
```

একই Email দ্বিতীয়বার Insert করলে Unique Violation হবে।

**PRIMARY KEY বনাম UNIQUE**

| PRIMARY KEY | UNIQUE |
|---|---|
| Row-এর প্রধান পরিচয় | Duplicate Value আটকায় |
| NULL অনুমোদিত নয় | সাধারণ UNIQUE Constraint একাধিক NULL অনুমোদন করে |
| একটি Table-এ একটি Primary Key Constraint | একাধিক UNIQUE Constraint থাকতে পারে |

PostgreSQL-এ চাইলে `UNIQUE NULLS NOT DISTINCT` ব্যবহার করে NULL-গুলোও একই Unique Value হিসেবে বিবেচনা করানো যায়।

### 6.4 CHECK

নিজের Business Rule অনুযায়ী Condition দেওয়া যায়।

**Age অবশ্যই ১৮ বা তার বেশি:**

```sql
age INTEGER CHECK (age >= 18)
```

**Age ১৮-এর বেশি এবং ৫০-এর কম:**

```sql
age INTEGER CHECK (age > 18 AND age < 50)
```

এখানে Boundary Value-গুলো খেয়াল করুন:

| Age | `age > 18 AND age < 50` | কারণ |
|---:|---|---|
| 17 | Reject | ১৮-এর কম |
| 18 | Reject | ১৮-এর সমান, বেশি নয় |
| 19 | Accept | Condition পূরণ করে |
| 49 | Accept | Condition পূরণ করে |
| 50 | Reject | ৫০-এর সমান, কম নয় |
| 51 | Reject | ৫০-এর বেশি |

**গুরুত্বপূর্ণ:** শুধু `CHECK (age > 18 AND age < 50)` দিলে `NULL` আটকায় না। PostgreSQL-এ CHECK Condition `TRUE` অথবা `NULL` হলে Row গ্রহণ হতে পারে। Age অবশ্যই দিতে হলে লিখুন:

```sql
age INTEGER NOT NULL CHECK (age > 18 AND age < 50)
```

### 6.5 DEFAULT

INSERT করার সময় কোনো Column বাদ দিলে তার Default Value ব্যবহার করা হয়।

```sql
CREATE TABLE users (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    role VARCHAR(20) DEFAULT 'user',
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);
```

```sql
INSERT INTO users (username)
VALUES ('sohan');
```

এখানে PostgreSQL `role`, `is_active` এবং `created_at`-এর Default Value বসাবে।

খেয়াল করুন:

- Column বাদ দিলে Default Value ব্যবহার হতে পারে।
- Column-এ স্পষ্টভাবে `DEFAULT` লিখলেও Default Value ব্যবহার হয়।
- স্পষ্টভাবে `NULL` দিলে Default Value ব্যবহার হয় না; NULL-ই Insert করার চেষ্টা হয়।

উদাহরণ:

```sql
-- role বাদ দেওয়া হয়েছে; Default 'user' হবে
INSERT INTO users (username) VALUES ('sohan');

-- Explicit DEFAULT; Default 'user' হবে
INSERT INTO users (username, role) VALUES ('rahim', DEFAULT);

-- Explicit NULL; role NULL হবে, যদি NOT NULL না থাকে
INSERT INTO users (username, role) VALUES ('karim', NULL);
```

### 6.6 FOREIGN KEY

একটি Table-এর Column-কে অন্য Table-এর Primary Key বা Unique Key-এর সঙ্গে সম্পর্কিত করে। এটি Referential Integrity নিশ্চিত করে।

উদাহরণ: একটি Department-এ অনেক Student থাকতে পারে।

**departments Table**

| id | name |
|---:|---|
| 1 | Computer Science |
| 2 | Electrical Engineering |
| 3 | Business Administration |

**students Table**

| id | username | department_id |
|---:|---|---:|
| 1 | sohan | 1 |
| 2 | rahim | 2 |
| 3 | karim | 1 |

এখানে `students.department_id` হলো `departments.id`-এর Foreign Key।

```sql
CREATE TABLE departments (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) UNIQUE NOT NULL
);

CREATE TABLE students (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    department_id INTEGER,
    CONSTRAINT fk_student_department
        FOREIGN KEY (department_id)
        REFERENCES departments(id)
);
```

`department_id`-তে এমন ID দিতে হবে, যা `departments` Table-এ আছে। তবে Column-টি NULL অনুমোদন করলে NULL দেওয়া যাবে।

#### ON DELETE-এর গুরুত্বপূর্ণ Options

```sql
FOREIGN KEY (department_id)
REFERENCES departments(id)
ON DELETE RESTRICT
```

| Option | অর্থ |
|---|---|
| `RESTRICT` | সম্পর্কিত Child Row থাকলে Parent Delete আটকায় |
| `CASCADE` | Parent Delete হলে সম্পর্কিত Child Row-ও Delete করে |
| `SET NULL` | Parent Delete হলে Child-এর Foreign Key NULL করে |
| `SET DEFAULT` | Child-এর Foreign Key Default Value করে |
| `NO ACTION` | Constraint Check-এর সময় Referential Integrity ভাঙলে Delete আটকায়; Deferred Constraint হলে Check পরে হতে পারে |

`CASCADE` সাবধানে ব্যবহার করুন। Parent Row Delete করলে অনেক Child Row-ও Delete হয়ে যেতে পারে।

---

## 7. INSERT দিয়ে Data যোগ করা

`INSERT INTO` দিয়ে Table-এ নতুন Row যোগ করা হয়।

### 7.1 একটি Row Insert

ধরি, Table:

```sql
CREATE TABLE students (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    age INTEGER CHECK (age > 18 AND age < 50)
);
```

একটি Row Insert:

```sql
INSERT INTO students (username, email, age)
VALUES ('md.sohan', 'sohan@gmail.com', 19);
```

ব্যাখ্যা:

- `INSERT INTO students` — কোন Table-এ Data যাবে।
- `(username, email, age)` — কোন Column-গুলোতে Data যাবে।
- `VALUES (...)` — প্রতিটি Column-এর Value।

`id` দেওয়া হয়নি, কারণ সেটি Identity Column; PostgreSQL নিজে Generate করবে।

### 7.2 এক Query-তে একাধিক Row Insert

```sql
INSERT INTO students (username, email, age)
VALUES
    ('sohan', 'sohan@gmail.com', 19),
    ('rahim', 'rahim@gmail.com', 22),
    ('karim', 'karim@gmail.com', 25);
```

একই Query-তে একাধিক Row Insert করার পদ্ধতি এটি। প্রতিটি Row-এর Value-র ক্রম Column List-এর ক্রমের সঙ্গে মিলতে হবে।

### 7.3 সব Column-এ Value দেওয়া বাধ্যতামূলক নয়

কোনো Column-এর Default থাকলে, অথবা সেটি NULL অনুমোদন করলে, Column List থেকে বাদ দেওয়া যায়।

```sql
CREATE TABLE accounts (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    role VARCHAR(20) DEFAULT 'user',
    is_active BOOLEAN DEFAULT TRUE
);

INSERT INTO accounts (username)
VALUES ('sohan');
```

### 7.4 RETURNING

Insert করা Row-এর Data সঙ্গে সঙ্গে ফেরত পেতে `RETURNING` ব্যবহার করা যায়। Backend API-তে এটি বিশেষভাবে উপকারী।

```sql
INSERT INTO students (username, email, age)
VALUES ('sohan', 'sohan@gmail.com', 19)
RETURNING *;
```

শুধু প্রয়োজনীয় Column ফেরত চাইলে:

```sql
INSERT INTO students (username, email, age)
VALUES ('rahim', 'rahim@gmail.com', 22)
RETURNING id, username, email;
```

Sensitive Column থাকলে `RETURNING *` এড়িয়ে প্রয়োজনীয় Column নির্দিষ্ট করুন।

---

## 8. আগের Table-এ Column যোগ করা — ALTER TABLE

আগে থেকেই তৈরি করা Table-এর Structure পরিবর্তন করতে `ALTER TABLE` ব্যবহার করা হয়। নতুন Column যোগ করার Syntax:

```sql
ALTER TABLE table_name
ADD COLUMN column_name data_type;
```

উদাহরণ: আগে থেকে `students` Table আছে, সেখানে `email` Column যোগ করতে চান:

```sql
ALTER TABLE students
ADD COLUMN email VARCHAR(100);
```

### Existing Table-এ NOT NULL / UNIQUE যোগ করার সময় সতর্কতা

যদি Table-এ আগে থেকেই Row থাকে, তাহলে এমন Column সরাসরি `NOT NULL` করে যোগ করলে সমস্যা হতে পারে—কারণ পুরোনো Row-গুলোর জন্য Value কী হবে তা নির্ধারিত নয়। নিরাপদ ধাপে কাজ করুন:

**ধাপ ১: Nullable Column যোগ করুন।**

```sql
ALTER TABLE students
ADD COLUMN email VARCHAR(100);
```

**ধাপ ২: প্রতিটি পুরোনো Row-এর জন্য সঠিক, আলাদা Email Backfill করুন।**

```sql
UPDATE students
SET email = 'sohan@gmail.com'
WHERE id = 1;

UPDATE students
SET email = 'rahim@gmail.com'
WHERE id = 2;
```

উপরের Email-গুলো কেবল উদাহরণ। আপনার প্রতিটি Row-এর জন্য বাস্তব ও Unique Email দিতে হবে।

**ধাপ ৩: Duplicate বা NULL আছে কি না পরীক্ষা করুন।**

```sql
SELECT *
FROM students
WHERE email IS NULL;

SELECT email, COUNT(*)
FROM students
GROUP BY email
HAVING COUNT(*) > 1;
```

**ধাপ ৪: Data ঠিক থাকলে Constraint যোগ করুন।**

```sql
ALTER TABLE students
ALTER COLUMN email SET NOT NULL;

ALTER TABLE students
ADD CONSTRAINT uq_students_email UNIQUE (email);
```

Table-এ Data না থাকলে শুরু থেকেই `NOT NULL` এবং `UNIQUE` দিয়ে Column যোগ করা সহজ।

### আরও কিছু ALTER TABLE উদাহরণ

Column-এর Data Type পরিবর্তন:

```sql
ALTER TABLE students
ALTER COLUMN age TYPE SMALLINT;
```

Column-এর নাম পরিবর্তন:

```sql
ALTER TABLE students
RENAME COLUMN username TO full_name;
```

Column মুছে ফেলা:

```sql
ALTER TABLE students
DROP COLUMN email;
```

> `DROP COLUMN` করলে সেই Column-এর Data হারিয়ে যাবে। Production Database-এ চালানোর আগে Backup ও Impact যাচাই করুন।

---

## 9. Data দেখা, পরিবর্তন ও মুছে ফেলার প্রাথমিক ধারণা

শুধু Data Insert করতে জানলেই Database ব্যবহার সম্পূর্ণ হয় না। Data পড়া, পরিবর্তন এবং মুছে ফেলার Command-ও জানা দরকার।

### 9.1 SELECT — Data দেখা

```sql
SELECT * FROM students;
```

নির্দিষ্ট Column:

```sql
SELECT id, username, email
FROM students;
```

শর্ত অনুযায়ী Data:

```sql
SELECT *
FROM students
WHERE age > 18;
```

### 9.2 UPDATE — Data পরিবর্তন

```sql
UPDATE students
SET age = 20
WHERE id = 1;
```

`WHERE` না দিলে Table-এর সব Row Update হতে পারে। তাই Update করার আগে Condition যাচাই করুন।

### 9.3 DELETE — Row মুছে ফেলা

```sql
DELETE FROM students
WHERE id = 1;
```

`WHERE` না দিলে Table-এর সব Row Delete হবে। Production-এ Delete চালানোর আগে একই Condition দিয়ে `SELECT` করে নিশ্চিত হওয়া ভালো:

```sql
SELECT * FROM students WHERE id = 1;
```

তারপর প্রয়োজন হলে DELETE চালান।

---

## 10. Practical Project: Student Management Database

এখন Data Types, Table, Constraints, Foreign Key এবং INSERT একসঙ্গে ব্যবহার করে একটি ছোট Database তৈরি করি।

### Project Requirement

আমাদের থাকবে:

- `departments` — Department-এর তথ্য।
- `students` — Student-এর তথ্য।
- একটি Department-এর অনেক Student থাকতে পারবে।
- প্রতিটি Student-এর Email Unique হবে।
- Student-এর বয়স ১৮-এর বেশি এবং ৫০-এর কম হতে হবে।

### Step 1: Departments Table তৈরি

```sql
CREATE TABLE departments (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) UNIQUE NOT NULL,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);
```

### Step 2: Students Table তৈরি

```sql
CREATE TABLE students (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    age INTEGER NOT NULL CHECK (age > 18 AND age < 50),
    department_id INTEGER NOT NULL,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT fk_student_department
        FOREIGN KEY (department_id)
        REFERENCES departments(id)
        ON DELETE RESTRICT
);
```

### Step 3: Department Insert

```sql
INSERT INTO departments (name)
VALUES
    ('Computer Science'),
    ('Electrical Engineering'),
    ('Business Administration')
RETURNING *;
```

### Step 4: Student Insert

নিচে Subquery ব্যবহার করা হয়েছে, যাতে Department-এর ID নিজে থেকে খুঁজে নেওয়া যায়। নতুন Database-এ ID 1, 2, 3 হবে—এমন ধরে নিতে হয় না।

```sql
INSERT INTO students (username, email, age, department_id)
VALUES
    (
        'md.sohan',
        'sohan@gmail.com',
        19,
        (SELECT id FROM departments WHERE name = 'Computer Science')
    ),
    (
        'rahim',
        'rahim@gmail.com',
        22,
        (SELECT id FROM departments WHERE name = 'Electrical Engineering')
    ),
    (
        'karim',
        'karim@gmail.com',
        25,
        (SELECT id FROM departments WHERE name = 'Computer Science')
    )
RETURNING *;
```

### Step 5: Data যাচাই

```sql
SELECT * FROM departments;

SELECT * FROM students;
```

### Step 6: Constraint পরীক্ষা

নিচের প্রতিটি Query আলাদাভাবে চালিয়ে Error কেন হচ্ছে বুঝুন। একই Email আগেই Insert করা থাকলে Duplicate Email Test ব্যর্থ হবে—এটাই প্রত্যাশিত।

**Test A — Duplicate Email:**

```sql
INSERT INTO students (username, email, age, department_id)
VALUES (
    'another_student',
    'sohan@gmail.com',
    21,
    (SELECT id FROM departments WHERE name = 'Computer Science')
);
```

Expected: `UNIQUE` Constraint Violation।

**Test B — Age সীমার বাইরে:**

```sql
INSERT INTO students (username, email, age, department_id)
VALUES (
    'test_user',
    'test1@gmail.com',
    18,
    (SELECT id FROM departments WHERE name = 'Computer Science')
);
```

Expected: `CHECK` Constraint Violation। কারণ Age অবশ্যই ১৮-এর বেশি হতে হবে।

**Test C — এমন Department ID যা নেই:**

```sql
INSERT INTO students (username, email, age, department_id)
VALUES ('test_user', 'test2@gmail.com', 21, 999999);
```

Expected: `FOREIGN KEY` Constraint Violation।

**Test D — Username বাদ দেওয়া:**

```sql
INSERT INTO students (email, age, department_id)
VALUES (
    'test3@gmail.com',
    21,
    (SELECT id FROM departments WHERE name = 'Computer Science')
);
```

Expected: `NOT NULL` Constraint Violation।

**Test E — NULL Age:**

```sql
INSERT INTO students (username, email, age, department_id)
VALUES (
    'test_user',
    'test4@gmail.com',
    NULL,
    (SELECT id FROM departments WHERE name = 'Computer Science')
);
```

Expected: `NOT NULL` Constraint Violation।

---

## 11. Node.js / TypeScript Backend থেকে PostgreSQL ব্যবহার

Backend Application-এ `pg` Package দিয়ে PostgreSQL Query চালানো যায়। User Input সরাসরি SQL String-এর সঙ্গে জুড়ে দেওয়া উচিত নয়। Parameterized Query ব্যবহার করুন।

Package Install:

```bash
npm install pg
npm install -D @types/pg
```

একটি সাধারণ Query Example:

```typescript
import { Pool } from "pg";

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
});

type CreateStudentInput = {
  username: string;
  email: string;
  age: number;
};

export async function createStudent(input: CreateStudentInput) {
  const { username, email, age } = input;

  const result = await pool.query(
    `INSERT INTO students (username, email, age, department_id)
     VALUES ($1, $2, $3, $4)
     RETURNING id, username, email, age, department_id`,
    [username, email, age, 1]
  );

  return result.rows[0];
}
```

এই Example-এ `department_id` হিসেবে `1` দেওয়া হয়েছে শুধু বোঝানোর জন্য। বাস্তব Application-এ Valid Department ID নিতে হবে এবং সেটি Database-এ আছে কি না নিশ্চিত করতে হবে।

### Parameterized Query কেন ব্যবহার করব?

এখানে `$1`, `$2`, `$3`, `$4` হলো Parameter Placeholder। `pg` আলাদাভাবে Value পাঠায়, ফলে User Input-কে SQL Query-এর অংশ হিসেবে Interpret করা হয় না। এটি SQL Injection-এর ঝুঁকি কমায়।

এভাবে লিখবেন না:

```typescript
// অনিরাপদ: User Input সরাসরি SQL String-এ জোড়া হচ্ছে
const sql = `SELECT * FROM students WHERE email = '${email}'`;
```

এভাবে লিখুন:

```typescript
const result = await pool.query(
  "SELECT id, username, email FROM students WHERE email = $1",
  [email]
);
```

> শুধু Parameterized Query ব্যবহার করলেই পুরো Application নিরাপদ হয়ে যায় না। Authentication, Authorization, Input Validation, Error Handling এবং Database Permission-ও ঠিকভাবে করতে হবে।

---

## 12. Common Mistakes ও Best Practices

### Common Mistakes

| ভুল | কেন সমস্যা | ভালো পদ্ধতি |
|---|---|---|
| সব Column-এ `VARCHAR` ব্যবহার | Data-এর প্রকৃতি বোঝায় না | উপযুক্ত Data Type নির্বাচন |
| Column Name ভুল লেখা | `INSERT` বা Query ব্যর্থ হয় | Table-এর Column Name যাচাই |
| Duplicate Email আটকানো হয়নি | একই Email একাধিক Row-তে আসতে পারে | `UNIQUE` Constraint |
| Negative Price বা Stock অনুমোদন | Invalid Business Data | প্রয়োজন অনুযায়ী `CHECK` |
| শুধু Backend Validation | অন্য Client থেকেও Invalid Data আসতে পারে | Database Constraint-ও ব্যবহার |
| `CHECK` থাকলেই NULL আটকাবে মনে করা | CHECK সাধারণত NULL-কে Reject করে না | প্রয়োজন হলে `NOT NULL` দিন |
| UPDATE / DELETE-এ WHERE ভুলে যাওয়া | অনেক Row পরিবর্তন বা মুছে যেতে পারে | আগে SELECT দিয়ে যাচাই |
| SQL String-এ User Input জোড়া | SQL Injection-এর ঝুঁকি | Parameterized Query |
| সবসময় `RETURNING *` | Sensitive Column ফেরত যেতে পারে | শুধু দরকারি Column ফেরত দিন |
| অকারণে `ON DELETE CASCADE` | এক Delete-এ অনেক Data মুছে যেতে পারে | Relationship অনুযায়ী Action বাছাই |

### Best Practices

1. Table ও Column-এর নাম অর্থপূর্ণ রাখুন; একটি Naming Convention ধারাবাহিকভাবে অনুসরণ করুন।
2. প্রতিটি Column-এর Data Type চিন্তা করে নির্বাচন করুন।
3. প্রতিটি Table-এর জন্য উপযুক্ত Primary Key রাখুন।
4. Email-এর মতো Unique হওয়া দরকার এমন Data-তে `UNIQUE` ব্যবহার করুন।
5. বাধ্যতামূলক Data-তে `NOT NULL` দিন।
6. Business Rule Database-এ `CHECK`, `UNIQUE`, `FOREIGN KEY` ইত্যাদির মাধ্যমে প্রয়োগ করুন।
7. Backend-এও User Input Validate করুন; Database Constraint-কে Backend Validation-এর বিকল্প ভাববেন না।
8. SQL Query-তে Parameterized Query ব্যবহার করুন।
9. Production Database-এ Schema পরিবর্তনের আগে Migration Plan ও Backup বিবেচনা করুন।
10. Production-এ `DROP`, `DELETE` বা বড় `UPDATE` চালানোর আগে Target Row যাচাই করুন।

---

## 13. Practice Exercises

নিজে Query লিখে সমাধান করুন। প্রথমে Exercise-এর Requirement পড়ে Table Design করুন, তারপর SQL চালিয়ে পরীক্ষা করুন।

### Exercise 1 — Products Table

`products` নামে Table তৈরি করুন:

- `id` — Auto-generated Primary Key।
- `name` — `VARCHAR(150)`, `NOT NULL`।
- `price` — `NUMERIC(10, 2)`, Negative হতে পারবে না।
- `stock` — `INTEGER`, Default `0`, Negative হতে পারবে না।
- `is_available` — `BOOLEAN`, Default `TRUE`।

### Exercise 2 — Users Table

`users` নামে Table তৈরি করুন:

- `id` — Auto-generated Primary Key।
- `username` — `NOT NULL`।
- `email` — `UNIQUE` এবং `NOT NULL`।
- `role` — Default `'user'`।
- `created_at` — Default `CURRENT_TIMESTAMP`।

### Exercise 3 — Multiple Insert

Products Table-এ অন্তত ৫টি Product Insert করুন। এক Query-তে একাধিক Row Insert করুন এবং `RETURNING *` ব্যবহার করুন।

### Exercise 4 — Relationship

`categories` এবং `products` Table তৈরি করুন।

- Category-এর `id` ও `name` থাকবে।
- Product-এর `category_id` থাকবে।
- `category_id` হবে Foreign Key।
- Invalid Category ID Insert করার চেষ্টা করে Constraint পরীক্ষা করুন।

### Exercise 5 — Constraint Testing

নিজের Table-এ আলাদাভাবে পরীক্ষা করুন:

- Duplicate Email।
- Negative Price।
- Negative Stock।
- Invalid Foreign Key।
- Required Name বাদ দিয়ে Insert।

### Exercise 6 — ALTER TABLE

আগে থেকে তৈরি `students` Table-এ `phone` নামে `VARCHAR(20)` Column যোগ করুন। এরপর Column-এর নাম `phone_number` করুন।

### Exercise 7 — CRUD

নিজের Table ব্যবহার করে:

- সব Record দেখান।
- একটি নির্দিষ্ট Record `WHERE` দিয়ে দেখান।
- একটি Record Update করুন।
- একটি Record Delete করুন।

---

## 14. নিজের শেখা যাচাই

নিচের প্রশ্নগুলোর উত্তর নিজের ভাষায় দিতে পারলে এই Lesson-এর Fundamentals ভালোভাবে আয়ত্ত হয়েছে:

1. SQL এবং PostgreSQL-এর পার্থক্য কী?
2. Table, Row এবং Column কী?
3. `VARCHAR` ও `TEXT` কখন ব্যবহার করবেন?
4. `INTEGER` ও `NUMERIC(10,2)`-এর পার্থক্য কী?
5. `PRIMARY KEY` ও `UNIQUE`-এর পার্থক্য কী?
6. `NOT NULL` কেন ব্যবহার করা হয়?
7. `CHECK (age > 18 AND age < 50)`-এ ১৮ ও ৫০ কেন গ্রহণযোগ্য নয়?
8. CHECK Constraint একা কেন NULL আটকায় না?
9. FOREIGN KEY কীভাবে দুটি Table-এর মধ্যে Relationship তৈরি করে?
10. `DEFAULT` এবং Explicit `NULL`-এর পার্থক্য কী?
11. আগে থেকে তৈরি Table-এ Column যোগ করতে কোন Command ব্যবহার করবেন?
12. `RETURNING` Backend API-তে কীভাবে কাজে লাগে?
13. `WHERE` ছাড়া UPDATE বা DELETE কেন বিপজ্জনক?
14. Parameterized Query SQL Injection-এর ঝুঁকি কীভাবে কমায়?

---

## 15. Beginner থেকে Intermediate Learning Roadmap

এই README-এর বিষয়গুলো আয়ত্ত করার পর নিচের ক্রমে PostgreSQL শিখতে পারেন:

| ধাপ | Topic | কী শিখবেন |
|---:|---|---|
| 1 | SQL Fundamentals | Data Types, CREATE TABLE, Constraints, INSERT |
| 2 | Data Retrieval | SELECT, WHERE, ORDER BY, LIMIT, DISTINCT |
| 3 | Filtering & Operators | AND, OR, IN, BETWEEN, LIKE, IS NULL |
| 4 | Updating & Deleting | UPDATE, DELETE, TRUNCATE এবং নিরাপদ ব্যবহার |
| 5 | SQL Functions | COUNT, SUM, AVG, MIN, MAX, GROUP BY, HAVING |
| 6 | Relationships | One-to-One, One-to-Many, Many-to-Many, Foreign Key |
| 7 | JOIN | INNER JOIN, LEFT JOIN, RIGHT JOIN, FULL JOIN |
| 8 | Database Design | ER Diagram, Normalization, Keys, Junction Table |
| 9 | Subqueries & CTE | Subquery, EXISTS, WITH / CTE |
| 10 | Transactions | BEGIN, COMMIT, ROLLBACK, ACID |
| 11 | Indexes | B-Tree Index, Composite Index, Query Planning |
| 12 | Performance | EXPLAIN, EXPLAIN ANALYZE, Query Optimization |
| 13 | Production Practice | Migrations, Backup, Permissions, Connection Pooling |

### শেখার কার্যকর পদ্ধতি

প্রতিটি Topic-এর জন্য এই Routine অনুসরণ করুন:

1. প্রথমে Concept বুঝুন—কেন এটি প্রয়োজন।
2. ছোট SQL Example নিজে লিখুন।
3. PostgreSQL-এ Query Execute করুন।
4. Valid এবং Invalid Data দিয়ে পরীক্ষা করুন।
5. Error Message পড়ুন এবং কারণ বের করুন।
6. ছোট Project-এ Concept প্রয়োগ করুন।
7. নিজের ভাষায় Note লিখুন এবং GitHub-এ Commit করুন।

---

## 16. Useful References

- [PostgreSQL Official Documentation](https://www.postgresql.org/docs/)
- [PostgreSQL — Data Types](https://www.postgresql.org/docs/current/datatype.html)
- [PostgreSQL — CREATE TABLE](https://www.postgresql.org/docs/current/sql-createtable.html)
- [PostgreSQL — Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
- [PostgreSQL — INSERT](https://www.postgresql.org/docs/current/sql-insert.html)
- [PostgreSQL — ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html)
- [node-postgres (`pg`) Documentation](https://node-postgres.com/)

---

## শেষ কথা

Database শেখার সবচেয়ে ভালো উপায় হলো নিয়মিত Query লেখা এবং Data নিয়ে পরীক্ষা করা। শুধু SQL Syntax মুখস্থ না করে প্রতিটি Constraint কেন দরকার, ভুল Data দিলে কী Error আসে, এবং Table-গুলোর মধ্যে Relationship কীভাবে কাজ করে—এসব বোঝার চেষ্টা করুন।

এই Fundamentals শক্ত হলে PostgreSQL-এর JOIN, Normalization, Transactions, Indexing এবং Production-level Database Engineering শেখার ভিত্তি তৈরি হবে।

**Happy Learning & Keep Practicing!**
