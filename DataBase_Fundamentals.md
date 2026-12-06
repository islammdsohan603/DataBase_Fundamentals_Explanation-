# Database Engineering: Fundamentals to Advanced

> A beginner-friendly, practical learning guide to database concepts,
> relational database design, and PostgreSQL.
>
> **Language:** বাংলা (technical terms in English)\
> **Example project:** Event Booking System\
> **Practice project:** Library Management System

------------------------------------------------------------------------

## সূচিপত্র

1.  [এই README কীভাবে ব্যবহার করবেন](#এই-readme-কীভাবে-ব্যবহার-করবেন)
2.  [Learning Roadmap](#learning-roadmap)
3.  [Mission 1 --- Database
    Fundamentals](#mission-1--database-fundamentals)
    -   [Data, Information, Database](#11-data-information-database)
    -   [DBMS, RDBMS, SQL এবং NoSQL](#12-dbms-rdbms-sql-এবং-nosql)
    -   [Database Models](#13-database-models)
4.  [Mission 2 --- Relational Database-এর
    Anatomy](#mission-2--relational-database-এর-anatomy)
    -   [Table, Row, Column, Cell](#21-table-row-column-cell)
    -   [Schema, Domain, Degree,
        Cardinality](#22-schema-domain-degree-cardinality)
    -   [Keys in Database](#23-keys-in-database)
5.  [Mission 3 --- Database Design
    Process](#mission-3--database-design-process)
    -   [Requirement Analysis](#31-requirement-analysis)
    -   [Identify Entities and
        Attributes](#32-identify-entities-and-attributes)
    -   [Relationships](#33-relationships)
    -   [ER Diagram](#34-er-diagram)
    -   [Normalization](#35-normalization)
    -   [Data Types and Constraints](#36-data-types-and-constraints)
    -   [Implementation and Testing](#37-implementation-and-testing)
6.  [Mission 4 --- Practical Database
    Design](#mission-4--practical-database-design)
7.  [Mission 5 --- SQL Fundamentals](#mission-5--sql-fundamentals)
8.  [Mission 6 --- Advanced Database
    Concepts](#mission-6--advanced-database-concepts)
9.  [Common Database Design Mistakes](#common-database-design-mistakes)
10. [Practice Projects](#practice-projects)
11. [Interview and Self-check
    Questions](#interview-and-self-check-questions)
12. [Glossary](#glossary)
13. [Recommended Learning Order](#recommended-learning-order)

------------------------------------------------------------------------

## এই README কীভাবে ব্যবহার করবেন

এই গাইডটি শুধু মুখস্থ করার জন্য নয়। প্রতিটি Topic পড়ার পর PostgreSQL-এ নিজে
SQL লিখে পরীক্ষা করুন।

প্রতিটি অধ্যায় শেখার সময় এই পদ্ধতি অনুসরণ করুন:

1.  **Understand:** ধারণাটি আগে বুঝুন।
2.  **Observe:** দেওয়া Example এবং Diagram দেখুন।
3.  **Practice:** নিজে SQL লিখুন।
4.  **Break it:** ভুল Data Insert বা Update করে Constraint কীভাবে কাজ করে
    দেখুন।
5.  **Explain:** নিজের ভাষায় বিষয়টি অন্য কাউকে বোঝানোর চেষ্টা করুন।

### শেখার জন্য প্রয়োজনীয় Tools

-   PostgreSQL --- Relational Database Management System
-   pgAdmin অথবা DBeaver --- Database GUI
-   VS Code --- Code Editor
-   Draw.io / diagrams.net --- ER Diagram আঁকার জন্য
-   Git ও GitHub --- Learning Notes এবং Project Version Control

------------------------------------------------------------------------

# Learning Roadmap

``` text
Database Fundamentals
        |
        v
Relational Database Concepts
        |
        v
Tables, Attributes, Domains and Keys
        |
        v
Relationships and ER Diagrams
        |
        v
Normalization
        |
        v
SQL and PostgreSQL
        |
        v
Transactions and Indexes
        |
        v
Query Optimization and Security
        |
        v
Backup, Recovery and Production Design
```

------------------------------------------------------------------------

# Mission 1 --- Database Fundamentals

## 1.1 Data, Information, Database

### Data কী?

Data হলো Raw Facts বা কাঁচা উপাত্ত, যেগুলো একা থাকলে সবসময় অর্থপূর্ণ
Information প্রকাশ করে না।

উদাহরণ:

``` text
85, 90, 75
```

এগুলো কিছু Number। এগুলো কোনো শিক্ষার্থীর Marks হতে পারে, কিন্তু Context ছাড়া
আমরা নিশ্চিত নই।

### Information কী?

Data-কে Process, Organize বা Interpret করার পর যখন অর্থপূর্ণ ফল পাওয়া যায়,
তখন তাকে Information বলে।

উদাহরণ:

``` text
Marks: 85, 90, 75
Average: 83.33
```

এখানে Average একটি অর্থপূর্ণ Information।

### Database কী?

Database হলো সম্পর্কযুক্ত Data-র একটি সুসংগঠিত Collection, যেখানে Data Store,
Retrieve, Update এবং Delete করা যায়।

উদাহরণ:

-   Student Management Database
-   Banking Database
-   E-commerce Database
-   Hospital Management Database
-   Event Booking Database

**মনে রাখুন:** Database Data সংরক্ষণ ও পরিচালনা করে। Application বা SQL
Query সেই Data থেকে প্রয়োজনীয় Information বের করতে পারে।

------------------------------------------------------------------------

## 1.2 DBMS, RDBMS, SQL এবং NoSQL

### DBMS (Database Management System)

DBMS হলো Software, যা Database তৈরি, সংরক্ষণ, পরিচালনা এবং Data Access
করতে সাহায্য করে।

উদাহরণ: PostgreSQL, MySQL, SQLite, MongoDB।

### RDBMS (Relational Database Management System)

RDBMS হলো এমন DBMS, যা Data-কে সাধারণত Table আকারে সংরক্ষণ করে এবং
Table-এর মধ্যে Relationship তৈরি করতে দেয়।

উদাহরণ:

-   PostgreSQL
-   MySQL
-   Microsoft SQL Server
-   Oracle Database

### SQL (Structured Query Language)

SQL হলো Relational Database-এর Data ও Structure নিয়ে কাজ করার Language।

``` sql
SELECT * FROM students;

INSERT INTO students (name, email)
VALUES ('Sohan', 'sohan@example.com');

UPDATE students
SET name = 'Sohan Islam'
WHERE id = 1;

DELETE FROM students
WHERE id = 1;
```

### NoSQL কী?

NoSQL Database হলো এমন Database System, যেগুলো Relational Table Model
ছাড়াও বিভিন্ন Data Model ব্যবহার করে।

উদাহরণ:

-   MongoDB --- Document
-   Redis --- Key-Value
-   Cassandra --- Wide-Column
-   Neo4j --- Graph

**গুরুত্বপূর্ণ:** NoSQL মানে Structure নেই, এমন নয়। প্রতিটি Database Model-এর
নিজস্ব Data Organization এবং Rules থাকে।

### SQL বনাম NoSQL

  -----------------------------------------------------------------------
  বিষয়                    SQL / Relational        NoSQL
  ----------------------- ----------------------- -----------------------
  Data Model              Table ও Relationship    Document, Key-Value,
                                                  Graph ইত্যাদি

  Schema                  সাধারণত আগে নির্ধারিত    Model অনুযায়ী Flexible
                                                  হতে পারে

  Relationship            Foreign Key, JOIN       Model অনুযায়ী Reference
                                                  বা Embedded Data

  ব্যবহার                  Banking, Booking, ERP   Cache, Content, Graph,
                                                  Distributed Workload

  উদাহরণ                  PostgreSQL, MySQL       MongoDB, Redis, Neo4j
  -----------------------------------------------------------------------

কোনটি ভালো, তা Project-এর Requirements-এর ওপর নির্ভর করে। SQL সবসময় ভালো
বা NoSQL সবসময় দ্রুত---এমন সাধারণ নিয়ম নেই।

------------------------------------------------------------------------

## 1.3 Database Models

Database Model হলো Data কীভাবে Organize, Store এবং Relate হবে তার
ধারণাগত কাঠামো।

### 1. Hierarchical Model

-   Tree Structure ব্যবহার করে।
-   Parent-Child Relationship থাকে।
-   একটি Child সাধারণত একটি Parent-এর অধীনে থাকে।
-   উদাহরণ: Organization → Department → Employee।

### 2. Network Model

-   Record-গুলোর মধ্যে একাধিক Connection থাকতে পারে।
-   একটি Record একাধিক Parent-এর সঙ্গে যুক্ত হতে পারে।
-   Historical database model হিসেবে গুরুত্বপূর্ণ।

### 3. Relational Model

-   Data Table-এ Store হয়।
-   Row, Column, Primary Key এবং Foreign Key ব্যবহার করে।
-   PostgreSQL এবং MySQL এই Model অনুসরণ করে।

### 4. Object-Oriented Model

-   Data Object এবং Class-এর ধারণা অনুযায়ী Organize হয়।
-   Object-এর মধ্যে State এবং Behavior থাকতে পারে।

### 5. Document Model

-   JSON-এর মতো Document আকারে Data Store হয়।
-   উদাহরণ: MongoDB।

### 6. Key-Value Model

-   প্রতিটি Value একটি Key দিয়ে Access করা হয়।
-   উদাহরণ: Redis।

### 7. Wide-Column / Column-Family Model

-   Column Family ভিত্তিক Data Organization।
-   Distributed এবং বড় Workload-এর ক্ষেত্রে ব্যবহৃত হয়।
-   উদাহরণ: Apache Cassandra, HBase।

### 8. Graph Model

-   Node এবং Edge দিয়ে Entity ও Relationship প্রকাশ করা হয়।
-   উদাহরণ: Social Network, Recommendation System।
-   Database: Neo4j।

------------------------------------------------------------------------

# Mission 2 --- Relational Database-এর Anatomy

## 2.1 Table, Row, Column, Cell

Relational Database-এ Data সাধারণত Table আকারে থাকে।

উদাহরণ: `students`

    id name    email                 age
  ---- ------- ------------------- -----
     1 Sohan   sohan@example.com      22
     2 Rahim   rahim@example.com      23
     3 Karim   karim@example.com      21

### গুরুত্বপূর্ণ Terminology

-   **Table / Relation:** সম্পর্কযুক্ত Data-র Table।
-   **Row / Tuple / Record:** একটি সম্পূর্ণ Record।
-   **Column / Attribute:** Record-এর একটি বৈশিষ্ট্য।
-   **Cell / Value:** একটি Row এবং Column-এর Intersection-এ থাকা Value।

## 2.2 Schema, Domain, Degree, Cardinality

### Relation Schema

Table-এর Structure বা Blueprint।

``` text
students(id, name, email, age)
```

এটি বোঝায় `students` Table-এ কোন কোন Attribute থাকবে।

### Domain

একটি Attribute-এ কোন ধরনের Value গ্রহণযোগ্য, সেটিই Domain।

উদাহরণ:

-   `age` → Positive Integer
-   `email` → Email Text
-   `gpa` → 0 থেকে 4-এর মধ্যে Number

বাস্তবে Data Type এবং Constraint দিয়ে Domain-এর নিয়ম enforce করা যায়।

### Degree

একটি Table-এ মোট Column বা Attribute-এর সংখ্যা।

উপরের `students` Table-এ Degree = 4।

### Cardinality

একটি Table-এ মোট Row বা Tuple-এর সংখ্যা।

উপরের `students` Table-এ Cardinality = 3।

> Note: Relationship-এর ক্ষেত্রে Cardinality শব্দটি 1:1, 1:N, M:N বোঝাতেও
> ব্যবহৃত হয়। Context দেখে অর্থ বুঝতে হবে।

### Relational Table-এর গুরুত্বপূর্ণ বৈশিষ্ট্য

-   প্রতিটি Column-এর একটি নির্দিষ্ট নাম থাকে।
-   প্রতিটি Column-এর Value একটি নির্ধারিত Domain অনুসরণ করে।
-   Relational Theory-তে Tuple-এর Order গুরুত্বপূর্ণ নয়।
-   Column-এর Order-ও Logical Meaning পরিবর্তন করে না।
-   Relational Theory-তে প্রতিটি Value Atomic হওয়া উচিত।
-   SQL Table-এ Constraint না থাকলে Duplicate Row সম্ভব।
-   `ORDER BY` ছাড়া Query Result-এর Row Order নিশ্চিত নয়।

------------------------------------------------------------------------

## 2.3 Keys in Database

Key হলো একটি বা একাধিক Attribute, যা Record Identify করতে অথবা Table-এর
মধ্যে Relationship তৈরি করতে সাহায্য করে।

### Super Key

যে Attribute বা Attribute Combination একটি Row-কে Uniquely Identify করতে
পারে, তাকে Super Key বলে।

ধরা যাক, `students` Table-এ `id` এবং `email` দুটোই Unique।

সম্ভাব্য Super Key:

``` text
{id}
{email}
{id, name}
{email, name}
{id, email}
```

Extra Attribute থাকলেও Super Key হতে পারে।

### Candidate Key

Minimal Super Key হলো Candidate Key। অর্থাৎ এর কোনো Attribute বাদ দিলে আর
Unique Identification থাকবে না।

উদাহরণ:

``` text
{id}
{email}
```

### Primary Key

Candidate Key-গুলোর মধ্যে যেটিকে প্রধান Identifier হিসেবে নির্বাচন করা হয়,
সেটি Primary Key।

``` sql
CREATE TABLE students (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE NOT NULL
);
```

Primary Key:

-   Unique হতে হবে।
-   NULL হতে পারবে না।
-   একটি Table-এ একটি Primary Key Constraint থাকে।
-   সেটি একাধিক Column নিয়ে Composite Primary Key হতে পারে।

### Alternate Key

যেসব Candidate Key Primary Key হিসেবে নির্বাচিত হয়নি, সেগুলো Alternate
Key।

উদাহরণ: `id` Primary Key হলে `email` Alternate Candidate Key হতে পারে।

### Foreign Key

একটি Table-এর Attribute যখন অন্য Table-এর Primary Key বা Unique Key-কে
Reference করে, তখন সেটি Foreign Key।

``` sql
CREATE TABLE departments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    department_id BIGINT REFERENCES departments(id)
);
```

Foreign Key Referential Integrity বজায় রাখতে সাহায্য করে।

### Composite Key

একাধিক Column একসঙ্গে একটি Record Uniquely Identify করলে তাকে Composite
Key বলে।

``` sql
CREATE TABLE student_courses (
    student_id BIGINT REFERENCES students(id),
    course_id BIGINT REFERENCES courses(id),
    PRIMARY KEY (student_id, course_id)
);
```

### Unique Constraint

একটি Column বা Column Combination-এ Duplicate Value আটকায়।

``` sql
email VARCHAR(150) UNIQUE
```

PostgreSQL-এ Default `UNIQUE` Constraint একাধিক NULL Value Allow করে।
প্রয়োজন হলে `NULLS NOT DISTINCT` ব্যবহার করে NULL-গুলোকেও একই হিসেবে
বিবেচনা করানো যায়।

### Natural Key

বাস্তব জীবনের অর্থপূর্ণ Attribute, যা Record Identify করতে পারে।

উদাহরণ: ISBN, Email (যদি Business Rule অনুযায়ী Unique হয়)।

### Surrogate Key

Database-এর জন্য তৈরি Artificial Identifier, যার নিজস্ব Business Meaning
নেই।

``` sql
id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY
```

### Key-এর পার্থক্য সংক্ষেপে

  Key             উদ্দেশ্য
  --------------- --------------------------------
  Super Key       Unique Identification
  Candidate Key   Minimal Super Key
  Primary Key     নির্বাচিত Candidate Key
  Alternate Key   নির্বাচিত না হওয়া Candidate Key
  Foreign Key     Table-এর মধ্যে Relationship
  Composite Key   একাধিক Column দিয়ে Key
  Unique          Duplicate Value আটকানো
  Natural Key     বাস্তব অর্থপূর্ণ Identifier
  Surrogate Key   Artificial Identifier

------------------------------------------------------------------------

# Mission 3 --- Database Design Process

Database Design হলো Requirement থেকে শুরু করে বাস্তব Database Schema তৈরি ও
যাচাই করার ধাপে ধাপে প্রক্রিয়া।

## Design Process Overview

``` text
1. Requirement Analysis
          |
          v
2. Identify Entities
          |
          v
3. Identify Attributes
          |
          v
4. Identify Relationships
          |
          v
5. Create ER Diagram
          |
          v
6. Normalize the Schema
          |
          v
7. Define Data Types and Constraints
          |
          v
8. Implement and Test
```

এই ধাপগুলো বাস্তবে সবসময় একবারে শেষ হয় না। Testing বা নতুন Requirement আসলে
Design-এ ফিরে গিয়ে পরিবর্তন করতে হতে পারে।

## 3.1 Requirement Analysis

প্রথমে বুঝতে হবে System কী করবে এবং Business Rules কী।

উদাহরণ: Event Booking System।

Requirements:

1.  User Register এবং Login করতে পারবে।
2.  User-এর Role হবে `attendee` অথবা `organizer`।
3.  শুধু Organizer Event Create করতে পারবে।
4.  Attendee এবং Organizer উভয়েই Event Book করতে পারবে।
5.  একজন User একাধিক Event Book করতে পারবে।
6.  একটি Event অনেক User-এর Booking গ্রহণ করতে পারবে।
7.  প্রতিটি Booking-এর Status থাকবে।

Requirement Analysis-এ প্রশ্ন করুন:

-   কোন কোন কাজ User করতে পারবে?
-   কোন কাজের অনুমতি কার আছে?
-   একই কাজ একাধিকবার করা যাবে কি?
-   Data কখন Create, Update বা Delete হবে?
-   কোনো Record Delete হলে Related Record-এর কী হবে?
-   Business Rule Database-এ Enforce করতে হবে, নাকি Application-এ?

**Output:** Clear Requirement Document এবং Business Rules।

## 3.2 Identify Entities and Attributes

Entity হলো এমন Object যার Data Store করতে হবে।

Event Booking System-এর Entities:

-   Users
-   Events
-   Bookings

Attributes:

### Users

  Attribute       Description
  --------------- -----------------------
  id              User ID
  name            User Name
  email           Email
  password_hash   Hashed Password
  role            attendee / organizer
  created_at      Account Creation Time

### Events

  Attribute      Description
  -------------- -------------------
  id             Event ID
  title          Event Title
  description    Event Description
  location       Event Location
  event_date     Event Date
  organizer_id   Event Creator

### Bookings

  Attribute      Description
  -------------- ------------------
  id             Booking ID
  user_id        Booking করা User
  event_id       Book করা Event
  status         Booking Status
  booking_date   Booking Time

একটি Entity সাধারণত Table-এ রূপ নেয় এবং Attribute সাধারণত Column-এ রূপ
নেয়।

## 3.3 Identify Relationships

### One-to-One (1:1)

একটি Record অন্য Table-এর একটি Record-এর সঙ্গে যুক্ত।

উদাহরণ: User এবং User Profile।

``` text
users 1 -------- 1 profiles
```

### One-to-Many (1:N)

একটি Record অন্য Table-এর অনেক Record-এর সঙ্গে যুক্ত হতে পারে।

উদাহরণ: একজন Organizer অনেক Event তৈরি করতে পারে।

``` text
users 1 -------- N events
```

`events.organizer_id` হবে Foreign Key।

### Many-to-Many (M:N)

একটি User অনেক Event Book করতে পারে এবং একটি Event অনেক User-এর মাধ্যমে
Book হতে পারে।

``` text
users 1 -------- N bookings N -------- 1 events
```

M:N Relationship বাস্তবায়নের জন্য Junction Table লাগে। এখানে `bookings`
সেই Junction Table।

**গুরুত্বপূর্ণ:** Booking শুধু দুইটি Foreign Key-এর Table নয়। এর নিজস্ব
Attributes আছে---যেমন Status, Booking Date, Payment Status ইত্যাদি। তাই
এটি একটি Associative Entity হিসেবেও বিবেচিত হতে পারে।

## 3.4 ER Diagram

ERD-এর পূর্ণরূপ Entity Relationship Diagram।

ER Diagram-এ দেখানো হয়:

-   Entity
-   Attribute
-   Primary Key
-   Foreign Key
-   Relationship
-   Cardinality

Text-based ERD:

``` text
+-------------------+
|       USERS       |
+-------------------+
| PK id             |
|    name           |
|    email          |
|    password_hash  |
|    role           |
+-------------------+
          |
          | 1
          |
          | N
+-------------------+
|       EVENTS      |
+-------------------+
| PK id             |
|    title          |
|    description    |
|    event_date     |
| FK organizer_id   |
+-------------------+

USERS 1 -------- N BOOKINGS N -------- 1 EVENTS

+-------------------+
|      BOOKINGS     |
+-------------------+
| PK id             |
| FK user_id        |
| FK event_id       |
|    status         |
|    booking_date   |
+-------------------+
```

উপরের Diagram-এ `USERS` থেকে `EVENTS` Relationship হলো Organizer হিসেবে
Event তৈরি করা। `USERS` থেকে `BOOKINGS` এবং `EVENTS` থেকে `BOOKINGS`
আলাদা Relationship।

ERD তৈরি করতে Draw.io / diagrams.net ব্যবহার করতে পারেন।

## 3.5 Normalization

Normalization হলো Data এমনভাবে Organize করার প্রক্রিয়া, যাতে অপ্রয়োজনীয়
Duplication কমে এবং Data Anomaly এড়ানো যায়।

### Unnormalized Example

  user_name   user_email          event_title
  ----------- ------------------- ----------------
  Sohan       sohan@example.com   Tech Summit
  Sohan       sohan@example.com   Web Conference
  Rahim       rahim@example.com   Tech Summit

এখানে User-এর তথ্য বারবার আছে।

সমস্যা:

-   Update Anomaly: Email পরিবর্তনে একাধিক Row Update করতে হয়।
-   Insertion Anomaly: Booking না থাকলে User-এর তথ্য রাখা কঠিন হতে পারে।
-   Deletion Anomaly: শেষ Booking মুছে ফেললে User-এর তথ্যও হারিয়ে যেতে
    পারে।

সমাধান: Users, Events এবং Bookings আলাদা করা।

### First Normal Form (1NF)

-   প্রতিটি Cell-এ একটি Atomic Value থাকবে।
-   Repeating Groups থাকবে না।
-   একই Column-এ একাধিক আলাদা Value গুঁজে রাখা যাবে না।

ভুল উদাহরণ:

    id name    phone_numbers
  ---- ------- ----------------
     1 Sohan   017..., 018...

প্রয়োজন অনুযায়ী Phone Numbers আলাদা Related Table-এ রাখা যেতে পারে।

### Second Normal Form (2NF)

-   Table অবশ্যই 1NF পূরণ করবে।
-   প্রতিটি Non-key Attribute পুরো Candidate Key-এর ওপর নির্ভরশীল হবে।
-   Composite Candidate Key-এর শুধু একটি অংশের ওপর Non-key Attribute নির্ভর
    করতে পারবে না।

### Third Normal Form (3NF)

-   Table অবশ্যই 2NF পূরণ করবে।
-   Non-key Attribute অন্য Non-key Attribute-এর মাধ্যমে নির্ভরশীল হবে না
    (transitive dependency দূর করতে হবে)।

**মনে রাখুন:** Normalization মানে অন্ধভাবে যত বেশি সম্ভব Table তৈরি করা নয়।
Business Requirement এবং Query Pattern বিবেচনা করতে হয়।

## 3.6 Data Types and Constraints

Data Type ঠিক করে একটি Column কী ধরনের Value Store করবে।

PostgreSQL-এর সাধারণ Data Types:

  Data Type      ব্যবহার
  -------------- -------------------------------
  SMALLINT       ছোট পূর্ণসংখ্যা
  INTEGER        পূর্ণসংখ্যা
  BIGINT         বড় পূর্ণসংখ্যা
  VARCHAR(n)     সীমিত দৈর্ঘ্যের Text
  TEXT           Text
  BOOLEAN        TRUE / FALSE
  NUMERIC(p,s)   Exact Decimal
  DATE           তারিখ
  TIME           সময়
  TIMESTAMP      Date এবং Time
  TIMESTAMPTZ    Time Zone-aware Timestamp
  UUID           Universally Unique Identifier
  JSONB          JSON Data

Constraints:

-   `PRIMARY KEY`
-   `FOREIGN KEY`
-   `NOT NULL`
-   `UNIQUE`
-   `CHECK`
-   `DEFAULT`

উদাহরণ:

``` sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,
    role VARCHAR(20) NOT NULL
        CHECK (role IN ('attendee', 'organizer')),
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

## 3.7 Implementation and Testing

Design সম্পন্ন হলে PostgreSQL-এ Schema তৈরি করুন।

``` sql
CREATE TABLE events (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    description TEXT,
    location VARCHAR(200),
    event_date TIMESTAMPTZ NOT NULL,
    organizer_id BIGINT NOT NULL REFERENCES users(id)
);
```

``` sql
CREATE TABLE bookings (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(id),
    event_id BIGINT NOT NULL REFERENCES events(id),
    status VARCHAR(20) NOT NULL DEFAULT 'pending'
        CHECK (status IN ('pending', 'confirmed', 'cancelled')),
    booking_date TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    UNIQUE (user_id, event_id)
);
```

### Test Cases

1.  Valid User Insert হয় কি?
2.  Duplicate Email আটকায় কি?
3.  Invalid Role আটকায় কি?
4.  Valid Organizer দিয়ে Event তৈরি হয় কি?
5.  Invalid Organizer ID দিয়ে Event তৈরি আটকায় কি?
6.  Valid User এবং Event দিয়ে Booking হয় কি?
7.  একই User একই Event দ্বিতীয়বার Book করতে পারে কি না---Business Rule
    অনুযায়ী যাচাই করুন।
8.  Invalid Booking Status আটকায় কি?

**সতর্কতা:** Foreign Key নিশ্চিত করে যে Organizer ID একটি বিদ্যমান User-কে
নির্দেশ করছে; কিন্তু সেই User-এর Role `organizer` কি না, তা সাধারণ Foreign
Key একা নিশ্চিত করে না। এটি Application Authorization বা উপযুক্ত Database
Design/Trigger/Composite Constraint দিয়ে Enforce করতে হয়।

------------------------------------------------------------------------

# Mission 4 --- Practical Database Design

## Event Booking System: Complete Starter Schema

নিচের Schema একটি Learning Example। Production System-এ Payment, Seat
Inventory, Cancellation Policy, Audit এবং Concurrency আরও বিস্তারিতভাবে
Design করতে হবে।

### 4.1 Create Database

``` sql
CREATE DATABASE event_booking;
```

তারপর `event_booking` Database-এ Connect করুন।

### 4.2 Users Table

``` sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,
    role VARCHAR(20) NOT NULL
        CHECK (role IN ('attendee', 'organizer')),
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

### 4.3 Events Table

``` sql
CREATE TABLE events (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    description TEXT,
    location VARCHAR(200),
    event_date TIMESTAMPTZ NOT NULL,
    total_seats INTEGER NOT NULL CHECK (total_seats > 0),
    available_seats INTEGER NOT NULL,
    price NUMERIC(10, 2) NOT NULL CHECK (price >= 0),
    organizer_id BIGINT NOT NULL REFERENCES users(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CHECK (
        available_seats >= 0
        AND available_seats <= total_seats
    )
);
```

### 4.4 Bookings Table

``` sql
CREATE TABLE bookings (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(id),
    event_id BIGINT NOT NULL REFERENCES events(id),
    quantity INTEGER NOT NULL DEFAULT 1 CHECK (quantity > 0),
    unit_price NUMERIC(10, 2) NOT NULL CHECK (unit_price >= 0),
    total_amount NUMERIC(12, 2)
        GENERATED ALWAYS AS (quantity * unit_price) STORED,
    status VARCHAR(20) NOT NULL DEFAULT 'pending'
        CHECK (status IN ('pending', 'confirmed', 'cancelled')),
    booking_date TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

এই Example-এ একই User একই Event-এর জন্য একাধিক Booking করতে পারবে। যদি
একবারই Booking অনুমোদন করতে চান, তাহলে `UNIQUE (user_id, event_id)` যোগ
করতে পারেন। Quantity ব্যবহারের কারণে একই Booking-এ একাধিক Seat নেওয়া
সম্ভব।

### 4.5 Sample Data

``` sql
INSERT INTO users (name, email, password_hash, role)
VALUES
('Sohan', 'sohan@example.com', 'hashed_password_1', 'organizer'),
('Rahim', 'rahim@example.com', 'hashed_password_2', 'attendee');
```

``` sql
INSERT INTO events (
    title,
    description,
    location,
    event_date,
    total_seats,
    available_seats,
    price,
    organizer_id
)
VALUES (
    'Backend Developer Meetup',
    'A practical backend development meetup',
    'Dhaka',
    '2027-01-15 10:00:00+06',
    100,
    100,
    500.00,
    1
);
```

``` sql
INSERT INTO bookings (
    user_id,
    event_id,
    quantity,
    unit_price
)
VALUES (2, 1, 2, 500.00);
```

এই Booking-এর Total Amount হবে:

``` text
quantity × unit_price
2 × 500 = 1000
```

> Demo Data-তে Password Hash-এর জায়গায় Placeholder দেওয়া হয়েছে। বাস্তব
> Application-এ Plain Text Password কখনো Store করবেন না। `bcrypt` বা
> উপযুক্ত Password Hashing Algorithm ব্যবহার করুন।

### 4.6 Important Design Considerations

-   Booking-এর সময় Event-এর বর্তমান Price `unit_price` হিসেবে সংরক্ষণ করলে
    ভবিষ্যতে Event-এর Price বদলালেও পুরোনো Booking-এর হিসাব ঠিক থাকবে।
-   `available_seats` আপডেট করার সময় Concurrent Booking বিবেচনা করতে
    হবে।
-   একই সময়ে একাধিক User শেষ Seat বুক করতে চাইলে Transaction এবং Row
    Locking প্রয়োজন হতে পারে।
-   `status` পরিবর্তনের সময় Seat ফেরত দেওয়ার Business Rule স্পষ্ট করতে হবে।
-   Payment এবং Booking Status আলাদা বিষয়। বাস্তব System-এ আলাদা Payment
    Table প্রয়োজন হতে পারে।
-   `organizer_id`-এর User সত্যিই Organizer কি না, Authorization Layer-এ
    যাচাই করতে হবে।

------------------------------------------------------------------------

# Mission 5 --- SQL Fundamentals

## 5.1 SQL Command Categories

### DDL --- Data Definition Language

Database Structure তৈরি বা পরিবর্তন করে।

``` sql
CREATE TABLE ...
ALTER TABLE ...
DROP TABLE ...
TRUNCATE TABLE ...
```

### DML --- Data Manipulation Language

Data Insert, Update, Delete করে।

``` sql
INSERT INTO ...
UPDATE ...
DELETE FROM ...
```

### DQL --- Data Query Language

Data Retrieve করে।

``` sql
SELECT * FROM users;
```

### DCL --- Data Control Language

Permission নিয়ন্ত্রণ করে।

``` sql
GRANT ...
REVOKE ...
```

### TCL --- Transaction Control Language

Transaction নিয়ন্ত্রণ করে।

``` sql
BEGIN;
COMMIT;
ROLLBACK;
SAVEPOINT;
```

## 5.2 CRUD Operations

CRUD অর্থ:

-   Create
-   Read
-   Update
-   Delete

``` sql
-- Create
INSERT INTO users (name, email, password_hash, role)
VALUES ('Karim', 'karim@example.com', 'hash_value', 'attendee');

-- Read
SELECT id, name, email, role
FROM users;

-- Update
UPDATE users
SET name = 'Karim Ahmed'
WHERE id = 3;

-- Delete
DELETE FROM users
WHERE id = 3;
```

**সতর্কতা:** `UPDATE` এবং `DELETE`-এ `WHERE` বাদ দিলে অনেক বা সব Row
পরিবর্তিত/মুছে যেতে পারে।

## 5.3 Filtering and Sorting

``` sql
SELECT *
FROM events
WHERE price > 500
ORDER BY event_date ASC;
```

সাধারণ Operators:

``` sql
=   <>   >   <   >=   <=
AND OR NOT
IN
BETWEEN
LIKE
IS NULL
```

## 5.4 Aggregate Functions

``` sql
SELECT
    COUNT(*) AS total_events,
    AVG(price) AS average_price,
    MIN(price) AS minimum_price,
    MAX(price) AS maximum_price,
    SUM(price) AS total_price
FROM events;
```

সাধারণ Aggregate Functions:

-   `COUNT()`
-   `SUM()`
-   `AVG()`
-   `MIN()`
-   `MAX()`

## 5.5 GROUP BY and HAVING

``` sql
SELECT organizer_id, COUNT(*) AS total_events
FROM events
GROUP BY organizer_id
HAVING COUNT(*) >= 2;
```

-   `WHERE` Group তৈরি হওয়ার আগে Row Filter করে।
-   `HAVING` Group তৈরি হওয়ার পরে Group Filter করে।

## 5.6 JOIN

একাধিক Table-এর Related Data একসঙ্গে Retrieve করতে JOIN ব্যবহার হয়।

### INNER JOIN

দুই Table-এ Matching Record থাকলে Result দেয়।

``` sql
SELECT
    bookings.id,
    users.name,
    events.title,
    bookings.status
FROM bookings
INNER JOIN users
    ON bookings.user_id = users.id
INNER JOIN events
    ON bookings.event_id = events.id;
```

### LEFT JOIN

Left Table-এর সব Row দেখায়; Right Table-এ Match না থাকলে Right-side
Column NULL হয়।

``` sql
SELECT
    users.name,
    bookings.id
FROM users
LEFT JOIN bookings
    ON users.id = bookings.user_id;
```

### RIGHT JOIN

Right Table-এর সব Row দেখায়।

### FULL OUTER JOIN

দুই Table-এর সব Row দেখায়; Match না থাকলে Missing Side NULL হয়।

## 5.7 Subquery

একটি Query-এর ভিতরে আরেকটি Query।

``` sql
SELECT *
FROM events
WHERE price > (
    SELECT AVG(price)
    FROM events
);
```

## 5.8 Index

Index Data দ্রুত খুঁজে পেতে সাহায্য করে, তবে অতিরিক্ত Index Storage এবং Write
Operation-এর খরচ বাড়ায়।

``` sql
CREATE INDEX idx_events_event_date
ON events(event_date);
```

Index Query-কে সবসময় দ্রুত করবে---এমন নিশ্চয়তা নেই। Query Plan দেখে সিদ্ধান্ত
নিতে হবে।

``` sql
EXPLAIN ANALYZE
SELECT *
FROM events
WHERE event_date >= CURRENT_TIMESTAMP;
```

------------------------------------------------------------------------

# Mission 6 --- Advanced Database Concepts

এই অংশগুলো Relational Database এবং PostgreSQL-এর Intermediate-to-Advanced
শেখার জন্য।

## 6.1 Transactions and ACID

Transaction হলো এক বা একাধিক Database Operation-এর একটি Logical Unit।

উদাহরণ: Booking Confirm করার সময় Seat কমানো এবং Booking Confirm
করা---দুটো কাজ একসঙ্গে সফল হওয়া প্রয়োজন।

``` sql
BEGIN;

UPDATE events
SET available_seats = available_seats - 2
WHERE id = 1
  AND available_seats >= 2;

-- Application must verify that exactly one event row was updated.
-- Then insert/confirm the booking in the same transaction.

COMMIT;
```

যদি কোনো ধাপ ব্যর্থ হয়:

``` sql
ROLLBACK;
```

বাস্তব Application-এ Transaction-এর মধ্যে সব সম্পর্কিত Operation রাখতে হবে
এবং প্রতিটি গুরুত্বপূর্ণ Update-এর affected row count যাচাই করতে হবে।

### ACID Properties

-   **Atomicity:** সব Operation সফল হবে, নতুবা Rollback হবে।
-   **Consistency:** Transaction Database-এর Rules বজায় রাখবে।
-   **Isolation:** Concurrent Transaction একে অন্যকে কীভাবে প্রভাবিত করবে
    তা নিয়ন্ত্রিত হবে।
-   **Durability:** Commit হওয়ার পর Data স্থায়ীভাবে সংরক্ষিত থাকবে।

## 6.2 Concurrency and Locking

একই সময়ে একাধিক User একই Data পরিবর্তন করতে পারে। এটিই Concurrency।

সমস্যা হতে পারে:

-   Lost Update
-   Dirty Read (Isolation Level অনুযায়ী)
-   Non-repeatable Read
-   Phantom Read
-   Double Booking

PostgreSQL-এ Row Lock:

``` sql
BEGIN;

SELECT *
FROM events
WHERE id = 1
FOR UPDATE;

-- Check available seats and update booking safely.

COMMIT;
```

`FOR UPDATE` সংশ্লিষ্ট Row-কে Lock করে, যাতে অন্য Transaction একই সময়ে সেটি
পরিবর্তন করতে না পারে। সঠিক Transaction এবং Error Handling প্রয়োজন।

## 6.3 Isolation Levels

SQL Standard-এর প্রধান Isolation Levels:

-   Read Uncommitted
-   Read Committed
-   Repeatable Read
-   Serializable

PostgreSQL-এ `Read Uncommitted` কার্যত `Read Committed`-এর মতো কাজ করে।

উচ্চ Isolation Level বেশি Consistency দিতে পারে, তবে Concurrency এবং
Retry-এর প্রয়োজন বাড়তে পারে।

## 6.4 Database Security

গুরুত্বপূর্ণ Security Practices:

-   Password Hash করে Store করুন।
-   Application-এ Least Privilege অনুসরণ করুন।
-   SQL Injection প্রতিরোধে Parameterized Query ব্যবহার করুন।
-   Database Credentials Environment Variable-এ রাখুন।
-   Sensitive Data Log করবেন না।
-   Database Network Access সীমিত করুন।
-   Regular Backup রাখুন।

Parameterized Query:

``` ts
const result = await pool.query(
  "SELECT id, name, email FROM users WHERE email = $1",
  [email]
);
```

String Concatenation করে User Input SQL-এর মধ্যে বসাবেন না।

## 6.5 Backup and Recovery

Database Backup হলো Data হারিয়ে গেলে পুনরুদ্ধারের জন্য Database-এর Copy
রাখা।

PostgreSQL Tools:

``` bash
pg_dump -U postgres -d event_booking -F c -f event_booking.backup
```

Restore:

``` bash
pg_restore -U postgres -d event_booking event_booking.backup
```

শুধু Backup তৈরি করলেই যথেষ্ট নয়। নিয়মিত Restore Test করতে হবে।

## 6.6 Query Optimization

Query Optimization-এর উদ্দেশ্য কম Resource ব্যবহার করে Query কার্যকরভাবে
Execute করা।

শিখতে হবে:

-   `EXPLAIN`
-   `EXPLAIN ANALYZE`
-   Index Scan বনাম Sequential Scan
-   Composite Index
-   Query Plan
-   JOIN Optimization
-   Pagination
-   Avoiding unnecessary columns
-   N+1 Query Problem

উদাহরণ:

``` sql
EXPLAIN ANALYZE
SELECT id, title, event_date
FROM events
WHERE organizer_id = 1
ORDER BY event_date DESC;
```

প্রয়োজন অনুযায়ী Composite Index:

``` sql
CREATE INDEX idx_events_organizer_date
ON events(organizer_id, event_date DESC);
```

Index Design Query Pattern-এর ওপর নির্ভর করে। অন্ধভাবে Index তৈরি করবেন
না।

## 6.7 Views

View হলো Stored Query-এর ওপর ভিত্তি করে তৈরি Virtual Table।

``` sql
CREATE VIEW confirmed_bookings AS
SELECT
    bookings.id,
    users.name,
    events.title,
    bookings.status
FROM bookings
JOIN users ON users.id = bookings.user_id
JOIN events ON events.id = bookings.event_id
WHERE bookings.status = 'confirmed';
```

ব্যবহার:

``` sql
SELECT * FROM confirmed_bookings;
```

## 6.8 Stored Functions and Procedures

Database-এর ভিতরে Reusable Logic রাখার জন্য PostgreSQL Function এবং
Procedure ব্যবহার করা যায়।

শেখার বিষয়:

-   PostgreSQL Functions
-   Procedures
-   Triggers
-   Trigger Functions
-   When to use application logic vs database logic

## 6.9 Partitioning and Scaling

বড় Database-এ Table Partitioning ব্যবহার করা যেতে পারে।

উদাহরণ:

-   Date অনুযায়ী Booking Table Partition
-   Region অনুযায়ী Data Partition

Scaling-এর ধারণা:

-   Vertical Scaling
-   Horizontal Scaling
-   Read Replica
-   Connection Pooling
-   Caching
-   Sharding

সব Project-এ এগুলো দরকার হয় না। Data Size, Traffic এবং Performance
Requirement অনুযায়ী ব্যবহার করতে হয়।

------------------------------------------------------------------------

# Common Database Design Mistakes

1.  Requirement না বুঝে Table তৈরি করা।
2.  সব Data একটি Table-এ রাখা।
3.  Many-to-Many Relationship-এ Junction Table না রাখা।
4.  Foreign Key না ব্যবহার করা।
5.  Password Plain Text-এ Store করা।
6.  সব Column-কে `TEXT` বানিয়ে ফেলা।
7.  Business Rule যাচাই না করে Constraint বাদ দেওয়া।
8.  Duplicate Data অপ্রয়োজনীয়ভাবে Store করা।
9.  Query Pattern না বুঝে অতিরিক্ত Index তৈরি করা।
10. Transaction ছাড়া একাধিক Related Operation চালানো।
11. `UPDATE` বা `DELETE`-এ `WHERE` ভুলে যাওয়া।
12. Backup তৈরি করলেও Restore Test না করা।
13. Application Authorization-কে Database Constraint-এর বিকল্প মনে করা।
14. `NULL`, Empty String এবং Zero-কে একই অর্থে ব্যবহার করা।

------------------------------------------------------------------------

# Practice Projects

## Project 1 --- Student Management System

Entities:

-   Students
-   Departments
-   Courses
-   Enrollments

Requirements:

-   একটি Department-এ অনেক Student থাকতে পারে।
-   একজন Student একাধিক Course-এ Enroll করতে পারে।
-   একটি Course-এ অনেক Student থাকতে পারে।
-   Enrollment-এর Grade এবং Enrollment Date থাকবে।

Practice:

-   PK এবং FK
-   M:N Relationship
-   Junction Table
-   JOIN
-   GROUP BY

## Project 2 --- Library Management System

Entities:

-   Authors
-   Books
-   Book Authors
-   Members
-   Borrowings

Requirements:

-   একজন Author একাধিক Book লিখতে পারে।
-   একটি Book একাধিক Author-এর লেখা হতে পারে।
-   একজন Member একাধিক Book Borrow করতে পারে।
-   একটি Book বিভিন্ন সময়ে বিভিন্ন Member Borrow করতে পারে।
-   Borrowing-এর Borrow Date, Due Date, Return Date এবং Status থাকবে।

Suggested Relationships:

``` text
authors 1 ---- N book_authors N ---- 1 books

members 1 ---- N borrowings N ---- 1 books
```

## Project 3 --- Event Booking System

Entities:

-   Users
-   Events
-   Bookings
-   Payments (future extension)

Requirements:

-   Organizer Event Create করবে।
-   Attendee এবং Organizer উভয়েই Booking করতে পারবে।
-   Booking-এ Quantity, Price এবং Status থাকবে।
-   Seat Availability ঠিক রাখতে হবে।
-   Payment এবং Booking Status আলাদাভাবে Design করতে হবে।

Practice:

-   Role-based Authorization
-   Foreign Keys
-   Transactions
-   Concurrency
-   Indexes
-   Query Optimization

------------------------------------------------------------------------

# Interview and Self-check Questions

নিজের বোঝাপড়া যাচাই করুন।

1.  Data এবং Information-এর মধ্যে পার্থক্য কী?
2.  DBMS এবং RDBMS কী?
3.  SQL এবং NoSQL-এর পার্থক্য কী?
4.  Relational Model কীভাবে কাজ করে?
5.  Tuple এবং Attribute কী?
6.  Degree এবং Cardinality-এর পার্থক্য কী?
7.  Super Key এবং Candidate Key-এর পার্থক্য কী?
8.  Primary Key এবং Unique Constraint-এর পার্থক্য কী?
9.  Foreign Key কেন ব্যবহার করা হয়?
10. Composite Key কখন প্রয়োজন?
11. Natural Key এবং Surrogate Key কী?
12. One-to-One, One-to-Many এবং Many-to-Many কী?
13. Many-to-Many Relationship সরাসরি বাস্তবায়ন না করে Junction Table কেন
    ব্যবহার করা হয়?
14. ER Diagram কেন তৈরি করা হয়?
15. Normalization কী এবং কেন প্রয়োজন?
16. 1NF, 2NF এবং 3NF কী?
17. Primary Key এবং Foreign Key-এর Data Type কেন সামঞ্জস্যপূর্ণ হওয়া উচিত?
18. Transaction কী?
19. ACID Properties ব্যাখ্যা করুন।
20. Index কী? Index-এর অসুবিধা কী?
21. SQL Injection কীভাবে প্রতিরোধ করবেন?
22. Concurrent Booking-এ একই Seat দুইজনকে বরাদ্দ হওয়া কীভাবে ঠেকাবেন?
23. Backup এবং Restore Test কেন গুরুত্বপূর্ণ?
24. Database Design-এ Business Rules কীভাবে প্রভাব ফেলে?

------------------------------------------------------------------------

# Glossary

  Term                    সহজ অর্থ
  ----------------------- -------------------------------------------------
  Database                সম্পর্কযুক্ত Data-র সুসংগঠিত Collection
  DBMS                    Database পরিচালনার Software
  RDBMS                   Relational Model-ভিত্তিক DBMS
  SQL                     Relational Database Query Language
  Entity                  যে Object-এর Data Store করা হয়
  Attribute               Entity-এর বৈশিষ্ট্য
  Relation                Relational Model-এর Table
  Tuple                   Row / Record
  Domain                  Attribute-এর অনুমোদিত Value Set
  Schema                  Database Structure / Blueprint
  Primary Key             নির্বাচিত Unique Identifier
  Foreign Key             অন্য Table-এর Key Reference
  Constraint              Data-এর ওপর Rule
  ERD                     Entity Relationship Diagram
  Normalization           Data Organization উন্নত করার প্রক্রিয়া
  Transaction             Logical Unit of Database Work
  ACID                    Transaction-এর চারটি গুরুত্বপূর্ণ Property
  Index                   Data দ্রুত খুঁজতে সাহায্যকারী Structure
  Query Plan              Database Query কীভাবে Execute করবে তার পরিকল্পনা
  Junction Table          M:N Relationship ভাঙার মধ্যবর্তী Table
  Referential Integrity   Foreign Key Relationship-এর Consistency

------------------------------------------------------------------------

# Recommended Learning Order

শুরু থেকে Advanced পর্যন্ত এই ক্রমে শিখুন:

-   [ ] Data, Information, Database
-   [ ] DBMS, RDBMS, SQL, NoSQL
-   [ ] Database Models
-   [ ] Table, Row, Column, Schema, Domain
-   [ ] Degree and Cardinality
-   [ ] Keys
-   [ ] Entities and Attributes
-   [ ] 1:1, 1:N, M:N Relationships
-   [ ] ER Diagram
-   [ ] 1NF, 2NF, 3NF
-   [ ] PostgreSQL Data Types
-   [ ] Constraints
-   [ ] CREATE, INSERT, SELECT, UPDATE, DELETE
-   [ ] WHERE, ORDER BY, GROUP BY, HAVING
-   [ ] JOIN and Subquery
-   [ ] Indexes and EXPLAIN ANALYZE
-   [ ] Transactions and ACID
-   [ ] Concurrency and Isolation
-   [ ] Security and Parameterized Queries
-   [ ] Backup and Recovery
-   [ ] Views, Functions, Procedures and Triggers
-   [ ] Partitioning, Scaling and Production Design

------------------------------------------------------------------------

## Final Advice

একজন ভালো Database Engineer হওয়ার জন্য শুধু SQL Syntax জানা যথেষ্ট নয়।
আপনাকে বুঝতে হবে:

-   Business Requirement থেকে Database Schema কীভাবে তৈরি হয়।
-   কোন Entity আলাদা Table হবে এবং কেন।
-   কোন Relationship-এর জন্য Foreign Key বা Junction Table প্রয়োজন।
-   কীভাবে Data Consistency বজায় রাখতে হয়।
-   কীভাবে Query Performance উন্নত করতে হয়।
-   কীভাবে Transaction, Security এবং Backup নিশ্চিত করতে হয়।

**Best Practice:** প্রতিটি Project-এর আগে Requirement লিখুন, ER Diagram
আঁকুন, তারপর Table Design করুন, এরপর SQL লিখুন। এতে Database Design করার
চিন্তাশক্তি তৈরি হবে।
