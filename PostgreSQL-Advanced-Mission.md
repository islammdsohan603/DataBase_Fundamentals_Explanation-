<<<<<<< HEAD
# PostgreSQL Advanced Mission
# University Course Management System

একটি University Course Management System-এর relational database তৈরি, পরিচালনা এবং বিশ্লেষণ করাই এই অ্যাসাইনমেন্টের লক্ষ্য। এখানে তুমি PostgreSQL-এর basic query থেকে শুরু করে `JOIN`, Aggregate Functions, Subquery, `CASE`, Transaction, View এবং Index-এর মতো গুরুত্বপূর্ণ database engineering concepts বাস্তবে প্রয়োগ করবে।

> **অ্যাসাইনমেন্টের ধরন:** Hands-on Database Engineering Project  
> **Database:** PostgreSQL  
> **Difficulty:** Intermediate → Advanced  
> **মোট নম্বর:** 100  
> **প্রস্তাবিত কাজের পদ্ধতি:** প্রতিটি Mission শেষ করে SQL file এবং query result সংরক্ষণ করবে।

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Learning Objectives](#2-learning-objectives)
3. [Business Requirements](#3-business-requirements)
4. [Database Design](#4-database-design)
5. [Table Requirements](#5-table-requirements)
6. [Relationship Overview](#6-relationship-overview)
7. [Mission 1 — Database Design and Table Creation](#7-mission-1--database-design-and-table-creation)
8. [Mission 2 — Insert Realistic Data](#8-mission-2--insert-realistic-data)
9. [Mission 3 — Filtering and Sorting](#9-mission-3--filtering-and-sorting)
10. [Mission 4 — JOIN and Relationship Analysis](#10-mission-4--join-and-relationship-analysis)
11. [Mission 5 — Aggregate Reports](#11-mission-5--aggregate-reports)
12. [Mission 6 — Subqueries](#12-mission-6--subqueries)
13. [Mission 7 — CASE Expressions](#13-mission-7--case-expressions)
14. [Mission 8 — UPDATE, DELETE and Data Integrity](#14-mission-8--update-delete-and-data-integrity)
15. [Mission 9 — Transactions and Seat Management](#15-mission-9--transactions-and-seat-management)
16. [Mission 10 — Views, Indexes and Query Performance](#16-mission-10--views-indexes-and-query-performance)
17. [Final Challenge — University Management Dashboard](#17-final-challenge--university-management-dashboard)
18. [Submission Folder Structure](#18-submission-folder-structure)
19. [Evaluation Rubric](#19-evaluation-rubric)
20. [Project Rules and Best Practices](#20-project-rules-and-best-practices)
21. [Common Mistakes to Avoid](#21-common-mistakes-to-avoid)
22. [Completion Checklist](#22-completion-checklist)

---

## 1. Project Overview

ধরো, একটি বিশ্ববিদ্যালয় তাদের academic এবং financial activities পরিচালনার জন্য একটি database system তৈরি করতে চায়। বিশ্ববিদ্যালয়ে বিভিন্ন Department রয়েছে। প্রতিটি Department-এ Students, Instructors এবং Courses থাকবে। Students বিভিন্ন Course-এ Enroll করতে পারবে। একটি Enrollment-এর বিপরীতে এক বা একাধিক Payment হতে পারে।

তোমার কাজ হলো PostgreSQL ব্যবহার করে এই database তৈরি করা এবং প্রয়োজনীয় data insert, update, delete ও analysis করা।

### System-এ যা যা পরিচালনা করা হবে

- Department management
- Student information
- Instructor information
- Course information
- Student course enrollment
- Enrollment payment records
- Academic এবং financial reports
- Course capacity বা seat management

### Business Scenario

একজন Student একটি Department-এর অধীনে বিশ্ববিদ্যালয়ে ভর্তি হবে। একজন Instructor একটি Department-এর অধীনে কাজ করবেন। একটি Course নির্দিষ্ট Department-এর অন্তর্ভুক্ত এবং একজন Instructor সেটি পরিচালনা করবেন। একজন Student একাধিক Course-এ Enroll করতে পারবেন এবং একটি Course-এ একাধিক Student Enroll করতে পারবেন।

একটি Enrollment-এর জন্য Student একবারে পুরো টাকা অথবা একাধিক কিস্তিতে Payment করতে পারবেন। তাই একটি Enrollment-এর বিপরীতে একাধিক Payment record থাকতে পারে।

---

## 2. Learning Objectives

এই Project সম্পন্ন করার পর তুমি নিচের বিষয়গুলো বাস্তবে ব্যবহার করতে পারবে:

- Relational Database Design
- Primary Key এবং Foreign Key
- One-to-Many Relationship
- Many-to-Many Relationship
- `IDENTITY` columns
- `NOT NULL`, `UNIQUE`, `CHECK`, `DEFAULT` constraints
- `INSERT`, `SELECT`, `UPDATE`, `DELETE`
- `WHERE`, `ORDER BY`, `DISTINCT`, `IN`
- `INNER JOIN`, `LEFT JOIN`
- `GROUP BY`, `HAVING`
- Aggregate Functions: `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`
- Subqueries: `IN`, `EXISTS`, `NOT EXISTS`
- `CASE` expressions
- `BEGIN`, `COMMIT`, `ROLLBACK`
- Row-level locking using `SELECT ... FOR UPDATE`
- Views
- Indexes
- `EXPLAIN` এবং `EXPLAIN ANALYZE`
- Data integrity এবং transaction safety

---

## 3. Business Requirements

Database তৈরির সময় নিচের নিয়মগুলো মানতে হবে।

1. প্রতিটি Department-এর একটি unique ID এবং unique name থাকবে।
2. একজন Student একটি Department-এর অন্তর্ভুক্ত হবে।
3. একজন Instructor একটি Department-এর অন্তর্ভুক্ত হবেন।
4. প্রতিটি Course একটি Department-এর অন্তর্ভুক্ত হবে।
5. প্রতিটি Course-এর জন্য একজন Instructor নির্ধারিত থাকবে।
6. একজন Student একাধিক Course-এ Enroll করতে পারবেন।
7. একটি Course-এ একাধিক Student Enroll করতে পারবেন।
8. একই Student একই Course-এ duplicate Enrollment করতে পারবেন না।
9. একটি Course-এর নির্দিষ্ট maximum student capacity থাকবে।
10. একটি Enrollment-এর বিপরীতে একাধিক Payment record থাকতে পারবে।
11. Negative salary, course fee, payment amount বা credit গ্রহণ করা যাবে না।
12. Student, Enrollment এবং Payment-এর status নির্দিষ্ট allowed values-এর মধ্যে থাকতে হবে।

**গুরুত্বপূর্ণ:** `max_students` হলো Course-এর সর্বোচ্চ capacity। বর্তমান design-এ `available_seats` নামে আলাদা column রাখা হয়নি। কতটি seat খালি আছে, তা Enrollment-এর active count থেকে হিসাব করতে হবে:

`available_seats = max_students - currently_enrolled_students`

এখানে `currently_enrolled_students` বলতে `status = 'enrolled'` এমন Enrollment-এর সংখ্যা বোঝাবে।

---

## 4. Database Design

এই Project-এ মোট ৬টি Table থাকবে:

| Table | কাজ |
|---|---|
| `departments` | বিশ্ববিদ্যালয়ের Department সংরক্ষণ |
| `students` | Student-এর ব্যক্তিগত ও academic তথ্য |
| `instructors` | Instructor-এর তথ্য |
| `courses` | Course, instructor এবং capacity |
| `enrollments` | Student কোন Course-এ Enroll করেছে |
| `payments` | Enrollment-এর Payment history |

### Suggested ER Diagram

নিচের Diagram-টি database relationship বোঝার জন্য দেওয়া হয়েছে। এটি দেখে নিজের হাতে ER Diagram তৈরি করার চেষ্টা করবে।

```mermaid
erDiagram
    DEPARTMENTS ||--o{ STUDENTS : has
    DEPARTMENTS ||--o{ INSTRUCTORS : employs
    DEPARTMENTS ||--o{ COURSES : offers
    INSTRUCTORS ||--o{ COURSES : teaches
    STUDENTS ||--o{ ENROLLMENTS : makes
    COURSES ||--o{ ENROLLMENTS : receives
    ENROLLMENTS ||--o{ PAYMENTS : has

    DEPARTMENTS {
        int department_id PK
        varchar department_name UK
        varchar office_location
    }

    STUDENTS {
        int student_id PK
        varchar first_name
        varchar last_name
        varchar email UK
        varchar phone UK
        date date_of_birth
        int department_id FK
        date admission_date
        varchar status
    }

    INSTRUCTORS {
        int instructor_id PK
        varchar full_name
        varchar email UK
        int department_id FK
        date joining_date
        numeric salary
    }

    COURSES {
        int course_id PK
        varchar course_name
        varchar course_code UK
        int department_id FK
        int instructor_id FK
        int credits
        numeric course_fee
        int max_students
    }

    ENROLLMENTS {
        int enrollment_id PK
        int student_id FK
        int course_id FK
        date enrollment_date
        varchar status
        varchar grade
    }

    PAYMENTS {
        int payment_id PK
        int enrollment_id FK
        numeric amount
        date payment_date
        varchar payment_method
        varchar payment_status
    }
```

---

## 5. Table Requirements

নিচের specification অনুসরণ করে Table তৈরি করবে। Data type প্রয়োজন অনুযায়ী নির্বাচন করতে পারবে, তবে constraints ও business rules অবশ্যই বজায় রাখতে হবে।

### 5.1 `departments`

| Column | Suggested Type | Rules |
|---|---|---|
| `department_id` | `INTEGER` | Primary Key, Identity |
| `department_name` | `VARCHAR(100)` | NOT NULL, UNIQUE |
| `office_location` | `VARCHAR(100)` | Optional |

**কাজ:** বিশ্ববিদ্যালয়ের Department-এর নাম এবং Office location সংরক্ষণ।

### 5.2 `students`

| Column | Suggested Type | Rules |
|---|---|---|
| `student_id` | `INTEGER` | Primary Key, Identity |
| `first_name` | `VARCHAR(50)` | NOT NULL |
| `last_name` | `VARCHAR(50)` | NOT NULL |
| `email` | `VARCHAR(120)` | NOT NULL, UNIQUE |
| `phone` | `VARCHAR(20)` | UNIQUE |
| `date_of_birth` | `DATE` | প্রয়োজন অনুযায়ী |
| `department_id` | `INTEGER` | Foreign Key → `departments.department_id` |
| `admission_date` | `DATE` | NOT NULL |
| `status` | `VARCHAR(20)` | Default `active`; allowed: `active`, `inactive`, `graduated`, `suspended` |

**কাজ:** Student-এর ব্যক্তিগত তথ্য, Department এবং academic status সংরক্ষণ।

### 5.3 `instructors`

| Column | Suggested Type | Rules |
|---|---|---|
| `instructor_id` | `INTEGER` | Primary Key, Identity |
| `full_name` | `VARCHAR(100)` | NOT NULL |
| `email` | `VARCHAR(120)` | NOT NULL, UNIQUE |
| `department_id` | `INTEGER` | Foreign Key → `departments.department_id` |
| `joining_date` | `DATE` | NOT NULL |
| `salary` | `NUMERIC(10,2)` | NOT NULL, CHECK salary >= 0 |

**কাজ:** Instructor-এর তথ্য, Department এবং salary সংরক্ষণ।

### 5.4 `courses`

| Column | Suggested Type | Rules |
|---|---|---|
| `course_id` | `INTEGER` | Primary Key, Identity |
| `course_name` | `VARCHAR(120)` | NOT NULL |
| `course_code` | `VARCHAR(20)` | NOT NULL, UNIQUE |
| `department_id` | `INTEGER` | Foreign Key → `departments.department_id` |
| `instructor_id` | `INTEGER` | Foreign Key → `instructors.instructor_id` |
| `credits` | `INTEGER` | CHECK credits > 0 |
| `course_fee` | `NUMERIC(10,2)` | CHECK course_fee >= 0 |
| `max_students` | `INTEGER` | CHECK max_students > 0 |

**কাজ:** Course-এর তথ্য, দায়িত্বপ্রাপ্ত Instructor, fee, credit এবং সর্বোচ্চ Student capacity সংরক্ষণ।

### 5.5 `enrollments`

| Column | Suggested Type | Rules |
|---|---|---|
| `enrollment_id` | `INTEGER` | Primary Key, Identity |
| `student_id` | `INTEGER` | Foreign Key → `students.student_id` |
| `course_id` | `INTEGER` | Foreign Key → `courses.course_id` |
| `enrollment_date` | `DATE` | NOT NULL |
| `status` | `VARCHAR(20)` | Default `enrolled`; allowed: `enrolled`, `completed`, `dropped` |
| `grade` | `VARCHAR(5)` | Optional |

**বিশেষ Constraint:** `student_id` এবং `course_id` একসঙ্গে `UNIQUE` হতে হবে। এর ফলে একই Student একই Course-এ duplicate Enrollment করতে পারবে না।

### 5.6 `payments`

| Column | Suggested Type | Rules |
|---|---|---|
| `payment_id` | `INTEGER` | Primary Key, Identity |
| `enrollment_id` | `INTEGER` | Foreign Key → `enrollments.enrollment_id` |
| `amount` | `NUMERIC(10,2)` | NOT NULL, CHECK amount > 0 |
| `payment_date` | `DATE` | NOT NULL |
| `payment_method` | `VARCHAR(30)` | Allowed: `cash`, `card`, `bank_transfer`, `mobile_banking` |
| `payment_status` | `VARCHAR(20)` | Default `pending`; allowed: `pending`, `completed`, `failed`, `refunded` |

**কাজ:** একজন Student-এর Enrollment-এর বিপরীতে করা Payment-এর history সংরক্ষণ।

**মনে রাখবে:** এক Enrollment-এর জন্য একাধিক Payment record হতে পারে। যেমন, একটি Course-এর Fee 10,000 টাকা হলে Student প্রথমে 4,000 টাকা এবং পরে 6,000 টাকা Payment করতে পারে।

---

## 6. Relationship Overview

| Relationship | Type | ব্যাখ্যা |
|---|---|---|
| Departments → Students | One-to-Many | একটি Department-এ অনেক Student থাকতে পারে |
| Departments → Instructors | One-to-Many | একটি Department-এ অনেক Instructor থাকতে পারেন |
| Departments → Courses | One-to-Many | একটি Department অনেক Course পরিচালনা করতে পারে |
| Instructors → Courses | One-to-Many | একজন Instructor একাধিক Course নিতে পারেন |
| Students → Enrollments | One-to-Many | একজন Student একাধিক Enrollment করতে পারেন |
| Courses → Enrollments | One-to-Many | একটি Course-এ অনেক Enrollment হতে পারে |
| Enrollments → Payments | One-to-Many | একটি Enrollment-এর একাধিক Payment record হতে পারে |

`students` এবং `courses`-এর মধ্যে সরাসরি Many-to-Many relationship তৈরি করা হয়নি। `enrollments` হলো Junction Table, যা এই relationship তৈরি করেছে।

---

## 7. Mission 1 — Database Design and Table Creation

**লক্ষ্য:** Database, Table, Primary Key, Foreign Key এবং Constraints তৈরি করা।

### Tasks

1. `university_management` নামে একটি Database তৈরি করো।
2. উপরের specification অনুযায়ী ৬টি Table তৈরি করো।
3. প্রতিটি Table-এ উপযুক্ত Primary Key ব্যবহার করো।
4. Foreign Key দিয়ে Table-গুলোর relationship তৈরি করো।
5. প্রয়োজনীয় `NOT NULL`, `UNIQUE`, `CHECK` এবং `DEFAULT` constraints যোগ করো।
6. `enrollments` Table-এ `(student_id, course_id)`-এর composite `UNIQUE` constraint যোগ করো।
7. প্রতিটি Table-এর constraints PostgreSQL catalog থেকে inspect করো।
8. Foreign Key-এর ক্ষেত্রে `ON DELETE` behavior কী হবে, তা ভেবে সিদ্ধান্ত নাও এবং README বা SQL comment-এ কারণ লেখো।

### যাচাই করার বিষয়

- কোনো Course-এর জন্য non-existing Department ব্যবহার করা যায় কি না।
- কোনো Student-এর duplicate email insert করা যায় কি না।
- Negative salary বা payment amount insert করা যায় কি না।
- একই Student একই Course-এ দ্বিতীয়বার Enroll করতে পারে কি না।
- Status-এর বাইরে অন্য কোনো value insert করা যায় কি না।

**Deliverable:** `02_create_tables.sql` এবং constraint verification query।

---

## 8. Mission 2 — Insert Realistic Data

**লক্ষ্য:** Relational data সঠিক order-এ insert করা।

নিচের minimum data insert করবে:

| Table | Minimum Rows |
|---|---:|
| `departments` | 5 |
| `students` | 20 |
| `instructors` | 8 |
| `courses` | 12 |
| `enrollments` | 30 |
| `payments` | 40 |

### Rules

1. প্রতিটি Department-এর নাম আলাদা হতে হবে।
2. Student এবং Instructor-এর email unique হতে হবে।
3. প্রতিটি Student-এর `department_id` অবশ্যই existing Department-এর হতে হবে।
4. প্রতিটি Course-এর Department এবং Instructor অবশ্যই existing record হতে হবে।
5. প্রতিটি Enrollment-এর Student এবং Course অবশ্যই existing হতে হবে।
6. একই Student একই Course-এ duplicate Enrollment করা যাবে না।
7. কিছু Enrollment-এর একাধিক Payment record রাখবে।
8. সব Payment-এর status `completed` হবে না; `pending`, `failed` এবং `refunded`-এর উদাহরণও রাখবে।
9. Student এবং Enrollment-এর বিভিন্ন status দিয়ে test data তৈরি করবে।

### Extra Challenge

এমন data তৈরি করো, যার মাধ্যমে নিচের সব ধরনের report তৈরি করা যায়:

- Enrollment নেই এমন Student
- Student নেই এমন Course
- একাধিক Payment করেছে এমন Enrollment
- একাধিক Course পড়ান এমন Instructor
- কোনো Department-এ একাধিক Course
- বিভিন্ন status-এর Student এবং Enrollment

**Deliverable:** প্রতিটি Table-এর জন্য আলাদা `.sql` file এবং row count verification query।

---

## 9. Mission 3 — Filtering and Sorting

**লক্ষ্য:** `SELECT`, `WHERE`, `ORDER BY`, `DISTINCT`, `IN`, `BETWEEN`, `LIKE` এবং logical operators ব্যবহার করা।

### Tasks

1. সব Active Student দেখাও।
2. নির্দিষ্ট একটি Department-এর Student দেখাও।
3. যেসব Student-এর admission date নির্দিষ্ট date range-এর মধ্যে, তাদের দেখাও।
4. যেসব Course-এর fee 5,000 থেকে 15,000-এর মধ্যে, তাদের দেখাও।
5. যেসব Course-এর credit 3 বা তার বেশি, তাদের দেখাও।
6. `completed` অথবা `enrolled` status-এর Enrollment দেখাও।
7. যেসব Student-এর নাম নির্দিষ্ট letter দিয়ে শুরু, তাদের খুঁজে বের করো।
8. Student-দের admission date অনুযায়ী নতুন থেকে পুরোনো সাজাও।
9. Course-এর unique credit values দেখাও।
10. Salary অনুযায়ী Instructor-দের highest to lowest সাজাও।

### Extra Challenge

একটি query তৈরি করো যেখানে একসঙ্গে `AND`, `OR`, `IN` এবং `ORDER BY` থাকবে।

**Deliverable:** `01_basic_queries.sql`

---

## 10. Mission 4 — JOIN and Relationship Analysis

**লক্ষ্য:** একাধিক Table-এর data relationalভাবে বের করা।

### Tasks

1. প্রতিটি Student-এর নামের সঙ্গে Department name দেখাও।
2. প্রতিটি Instructor-এর নাম এবং Department name দেখাও।
3. প্রতিটি Course-এর নাম, Course code এবং Instructor name দেখাও।
4. প্রতিটি Course-এর নামের সঙ্গে Department name দেখাও।
5. প্রতিটি Enrollment-এর Student name এবং Course name দেখাও।
6. প্রতিটি Enrollment-এর সঙ্গে Payment record দেখাও।
7. এমন Student খুঁজে বের করো যারা কখনো কোনো Course-এ Enroll করেনি।
8. এমন Course খুঁজে বের করো যেখানে এখনো কোনো Student Enroll করেনি।
9. প্রতিটি Student-এর নাম এবং মোট Enrollment সংখ্যা দেখাও; Enrollment না থাকলেও Student-কে result-এ রাখতে হবে।
10. প্রতিটি Course-এর নাম এবং মোট Enrolled Student সংখ্যা দেখাও।

### Requirements

- প্রয়োজন অনুযায়ী `INNER JOIN` ব্যবহার করবে।
- unmatched records বাদ দেওয়া যাবে না—এমন ক্ষেত্রে `LEFT JOIN` ব্যবহার করবে।
- Table alias ব্যবহার করবে।
- ambiguous column name এড়াতে `table_alias.column_name` লিখবে।

### Extra Challenge

একটি query তৈরি করো যেখানে কমপক্ষে চারটি Table JOIN হবে।

**Deliverable:** `02_joins.sql`

---

## 11. Mission 5 — Aggregate Reports

**লক্ষ্য:** Aggregate Functions, `GROUP BY` এবং `HAVING` ব্যবহার করে report তৈরি করা।

### Tasks

1. মোট Student সংখ্যা বের করো।
2. মোট Instructor সংখ্যা বের করো।
3. প্রতিটি Department-এ কতজন Student আছে তা বের করো।
4. প্রতিটি Department-এ কতটি Course আছে তা বের করো।
5. প্রতিটি Course-এর মোট Enrollment সংখ্যা বের করো।
6. প্রতিটি Instructor কতটি Course পরিচালনা করছেন তা বের করো।
7. প্রতিটি Course-এর গড় Student Enrollment count বের করো—প্রয়োজনীয়ভাবে উপযুক্ত grouping ব্যবহার করবে।
8. প্রতিটি Course-এর total completed Payment amount বের করো।
9. মোট completed Payment amount বা collected revenue বের করো।
10. যেসব Department-এ 3 জনের বেশি Student আছে, সেগুলো দেখাও।

### Aggregate Functions

| Function | কাজ |
|---|---|
| `COUNT()` | Row বা value গণনা |
| `SUM()` | মোট যোগফল |
| `AVG()` | গড় |
| `MAX()` | সর্বোচ্চ value |
| `MIN()` | সর্বনিম্ন value |

### Important Rule

- Row-level filtering-এর জন্য `WHERE` ব্যবহার করবে।
- Group তৈরি হওয়ার পর group filter করার জন্য `HAVING` ব্যবহার করবে।
- `LEFT JOIN`-এর পরে related row count করতে অনেক ক্ষেত্রে `COUNT(child_table.id)` ব্যবহার করা দরকার; `COUNT(*)` এবং `COUNT(column)`-এর পার্থক্য বুঝে ব্যবহার করবে।

**Deliverable:** `03_aggregate_queries.sql`

---

## 12. Mission 6 — Subqueries

**লক্ষ্য:** একটি Query-এর মধ্যে আরেকটি Query ব্যবহার করে data retrieve করা।

### Tasks

1. Average course fee-এর চেয়ে বেশি fee এমন Course খুঁজে বের করো।
2. যেসব Student অন্তত একটি Course-এ Enroll করেছে, তাদের `IN` ব্যবহার করে খুঁজে বের করো।
3. `EXISTS` ব্যবহার করে Enrollment আছে এমন Student খুঁজে বের করো।
4. `NOT EXISTS` ব্যবহার করে Enrollment নেই এমন Student খুঁজে বের করো।
5. যেসব Instructor অন্তত একটি Course পরিচালনা করেন, তাদের খুঁজে বের করো।
6. যেসব Course-এর Enrollment count কোনো Course-এর average enrollment count-এর চেয়ে বেশি, সেগুলো বের করো।
7. সর্বোচ্চ salary পাওয়া Instructor-এর তথ্য বের করো।

### Concepts to Practice

- Scalar Subquery
- Multiple-row Subquery
- `IN`
- `EXISTS`
- `NOT EXISTS`
- Correlated Subquery

### Extra Challenge

একই business problem `JOIN` এবং `EXISTS`—দুইভাবে solve করো। দুই পদ্ধতির logic তুলনা করে SQL comment-এ লিখো।

**Deliverable:** `04_subqueries.sql`

---

## 13. Mission 7 — CASE Expressions

**লক্ষ্য:** Query result-এর মধ্যে conditional category বা label তৈরি করা।

### Tasks

1. Student status অনুযায়ী readable label তৈরি করো।
2. Course fee অনুযায়ী `Low Fee`, `Medium Fee`, `High Fee` category তৈরি করো।
3. Instructor salary অনুযায়ী salary level তৈরি করো।
4. Course-এর capacity এবং Enrollment count তুলনা করে `Available`, `Almost Full`, `Full` label তৈরি করো।
5. Enrollment status অনুযায়ী readable message দেখাও।
6. Payment status অনুযায়ী `Paid`, `Pending`, `Failed` বা `Refunded` category তৈরি করো।

### Extra Challenge

একটি Course report তৈরি করো, যেখানে থাকবে:

- Course name
- Maximum capacity
- Current enrolled count
- Available seats
- Capacity status

**Deliverable:** `05_case_expressions.sql`

---

## 14. Mission 8 — UPDATE, DELETE and Data Integrity

**লক্ষ্য:** Existing data পরিবর্তন এবং নিরাপদে delete করা।

### Tasks

1. একজন Student-এর phone number update করো।
2. একজন Instructor-এর salary update করো।
3. একটি Course-এর fee update করো।
4. একটি Student-এর status `inactive` করো।
5. একটি Enrollment-এর status `completed` করো।
6. একটি Payment-এর status `completed` করো।
7. এমন একটি Student delete করার চেষ্টা করো যার Enrollment record আছে—Foreign Key কীভাবে আচরণ করে তা পর্যবেক্ষণ করো।
8. Test data-এর মধ্যে dependency না থাকা একটি record delete করো।
9. `UPDATE` এবং `DELETE` চালানোর আগে একই condition দিয়ে `SELECT` করে affected rows যাচাই করো।

### Safety Rules

- অপ্রয়োজনীয়ভাবে `WHERE` ছাড়া `UPDATE` বা `DELETE` চালাবে না।
- গুরুত্বপূর্ণ data delete করার আগে transaction ব্যবহার করার অভ্যাস করো।
- Foreign Key constraint bypass বা disable করে data delete করবে না।
- `ON DELETE CASCADE` ব্যবহার করার আগে তার প্রভাব বুঝবে। Academic history সংরক্ষণ করা প্রয়োজন হলে restricted deletion বেশি উপযুক্ত হতে পারে।

**Deliverable:** `06_update_delete.sql`

---

## 15. Mission 9 — Transactions and Seat Management

**লক্ষ্য:** একাধিক SQL operation-কে একটি atomic unit হিসেবে পরিচালনা করা।

### Business Problem

একজন Active Student একটি Course-এ Enroll করতে চায়। কিন্তু Course-এর seat capacity পূর্ণ হয়ে গেলে নতুন Enrollment গ্রহণ করা যাবে না।

Enrollment তৈরি করার সময়:

1. Student আছে কি না যাচাই করতে হবে।
2. Student-এর status `active` কি না যাচাই করতে হবে।
3. Course আছে কি না যাচাই করতে হবে।
4. Course-এর current active Enrollment count বের করতে হবে।
5. Current count যদি `max_students`-এর সমান বা বেশি হয়, Enrollment করা যাবে না।
6. Student আগে থেকেই একই Course-এ Enroll করেছে কি না যাচাই করতে হবে।
7. সব validation ঠিক থাকলে Enrollment insert করতে হবে।
8. প্রয়োজনীয় Payment record insert করতে হবে।
9. সব operation সফল হলে `COMMIT` করতে হবে।
10. কোনো operation ব্যর্থ হলে `ROLLBACK` করতে হবে।

### Tasks

1. `BEGIN` ব্যবহার করে Transaction শুরু করো।
2. Student এবং Course-এর validity যাচাই করো।
3. Course-এর current seat availability হিসাব করো।
4. Enrollment insert করো।
5. Payment insert করো।
6. সব কাজ সফল হলে `COMMIT` করো।
7. ইচ্ছাকৃতভাবে একটি operation ব্যর্থ করিয়ে `ROLLBACK` পরীক্ষা করো।
8. Rollback-এর পরে database-এ কোনো partial Enrollment বা Payment থেকে গেছে কি না যাচাই করো।

### Advanced Challenge — Concurrent Enrollment

ধরো, একটি Course-এ মাত্র ১টি seat বাকি আছে। একই সময়ে দুইজন Student শেষ seat-টি নিতে চেষ্টা করছে। সাধারণ read-then-insert logic-এ race condition হতে পারে।

এই সমস্যা নিয়ে গবেষণা ও practice করো:

- `SELECT ... FOR UPDATE`
- Row-level lock
- Transaction isolation-এর ধারণা
- Lock নেওয়ার পরে capacity পুনরায় যাচাই

এই Project-এর schema-তে `available_seats` stored column নেই। তাই Course row lock করে active Enrollment count যাচাই করার পদ্ধতি practice করতে পারো।

**গুরুত্বপূর্ণ:** `SELECT ... FOR UPDATE` অবশ্যই Transaction-এর ভেতরে ব্যবহার করবে। শুধু একটি SELECT query লিখলেই locking-এর উদ্দেশ্য পূরণ হবে না।

**Deliverable:** `07_transactions.sql` এবং transaction success/rollback-এর screenshots বা test notes।

---

## 16. Mission 10 — Views, Indexes and Query Performance

**লক্ষ্য:** Frequently used reports সহজ করা এবং query performance সম্পর্কে ধারণা তৈরি করা।

### Part A — Views

নিচের View তৈরি করো:

1. `student_details_view` — Student name, email এবং Department name।
2. `course_details_view` — Course name, code, Department এবং Instructor name।
3. `enrollment_details_view` — Student name, Course name, enrollment date এবং status।
4. `payment_summary_view` — Enrollment অনুযায়ী total completed payment amount।

### Part B — Indexes

Business query দেখে প্রয়োজনীয় Index তৈরি করো। যেমন:

1. Student email দিয়ে frequently search করা।
2. Course code দিয়ে Course খোঁজা।
3. Enrollment-এর Student বা Course অনুযায়ী filter করা।
4. Payment-এর Enrollment এবং status অনুযায়ী report তৈরি করা।

Index তৈরি করার আগে প্রশ্ন করো:

- কোন column-এ search বা filtering বেশি হচ্ছে?
- কোন column JOIN-এ ব্যবহৃত হচ্ছে?
- Table-এর size কত?
- Index তৈরি করলে INSERT/UPDATE-এর ওপর কী প্রভাব পড়বে?

**মনে রাখবে:** Primary Key এবং UNIQUE constraint-এর জন্য PostgreSQL স্বয়ংক্রিয়ভাবে unique index তৈরি করে। একই column-এ অকারণে duplicate index তৈরি করবে না।

### Part C — EXPLAIN

1. একটি গুরুত্বপূর্ণ SELECT query বেছে নাও।
2. Index তৈরির আগে `EXPLAIN` দিয়ে query plan দেখো।
3. প্রয়োজনীয় Index তৈরি করো।
4. আবার `EXPLAIN` চালিয়ে plan তুলনা করো।
5. সম্ভব হলে `EXPLAIN (ANALYZE, BUFFERS)` দিয়ে বাস্তব execution measure করো।

**সতর্কতা:** `EXPLAIN ANALYZE` query execute করে। তাই এটি ব্যবহার করার আগে query-টি নিরাপদ কি না যাচাই করবে। বিশেষ করে `UPDATE` বা `DELETE`-এর ক্ষেত্রে সতর্ক থাকবে।

**Deliverable:** `08_views_indexes.sql` এবং query plan comparison notes।

---

## 17. Final Challenge — University Management Dashboard

এখন সব Mission-এর শেখা বিষয় ব্যবহার করে একটি Management Report তৈরি করো।

একটি SQL file-এ নিচের Report-গুলো তৈরি করবে।

### Report 1 — University Summary

- Total Departments
- Total Students
- Total Instructors
- Total Courses
- Total Enrollments
- Total completed Payment amount

### Report 2 — Department Performance

প্রতিটি Department-এর জন্য:

- Department name
- Total Students
- Total Instructors
- Total Courses
- Total Enrollments

### Report 3 — Course Performance

প্রতিটি Course-এর জন্য:

- Course name
- Course code
- Instructor name
- Maximum Students
- Current Enrolled Students
- Available Seats
- Total completed Payment amount

### Report 4 — Student Academic Summary

প্রতিটি Student-এর জন্য:

- Student name
- Department
- Total Enrollments
- Completed Courses
- Active Enrollments

যাদের কোনো Enrollment নেই, তাদেরও report-এ রাখতে হবে।

### Report 5 — Payment Summary

- Total completed payments
- Total pending payments
- Total failed payments
- Total refunded payments
- Total collected revenue

**Revenue calculation rule:** `payment_status = 'completed'` এমন Payment-গুলোর `amount` যোগ করে collected revenue বের করবে। `pending`, `failed` বা `refunded` amount-কে collected revenue হিসেবে গণনা করবে না।

---

## 18. Submission Folder Structure

GitHub repository-তে নিচের structure অনুসরণ করতে পারো:

```text
university-management-database/
│
├── README.md
│
├── database/
│   ├── 01_create_database.sql
│   ├── 02_create_tables.sql
│   ├── 03_insert_departments.sql
│   ├── 04_insert_students.sql
│   ├── 05_insert_instructors.sql
│   ├── 06_insert_courses.sql
│   ├── 07_insert_enrollments.sql
│   └── 08_insert_payments.sql
│
├── queries/
│   ├── 01_basic_queries.sql
│   ├── 02_joins.sql
│   ├── 03_aggregate_queries.sql
│   ├── 04_subqueries.sql
│   ├── 05_case_expressions.sql
│   ├── 06_update_delete.sql
│   ├── 07_transactions.sql
│   ├── 08_views_indexes.sql
│   └── 09_final_reports.sql
│
└── screenshots/
    └── query-results/
```

### File Management Rules

- প্রতিটি Mission-এর query আলাদা SQL file-এ রাখবে।
- SQL file-এ প্রয়োজনীয় comment লিখবে।
- Query-এর output বা গুরুত্বপূর্ণ test-এর screenshot সংরক্ষণ করবে।
- File name দেখে যেন বোঝা যায় সেখানে কী আছে।
- `README.md`-এ project overview, relationship এবং শেখা concepts লিখবে।
- GitHub-এ নিয়মিত commit করবে।

### SQL Comment Example

```sql
-- Mission 4: Show each student's department name.
-- This query demonstrates INNER JOIN.

SELECT
    s.first_name,
    s.last_name,
    d.department_name
FROM students AS s
INNER JOIN departments AS d
    ON s.department_id = d.department_id;
```

এটি শুধু comment লেখার format বোঝানোর উদাহরণ; নিজের query নিজে তৈরি করবে।

---

## 19. Evaluation Rubric

| Section | Marks |
|---|---:|
| Database design and relationships | 15 |
| Tables and constraints | 10 |
| Realistic data insertion | 10 |
| Filtering and sorting | 10 |
| JOIN and relationship analysis | 15 |
| Aggregate reports | 10 |
| Subqueries and CASE expressions | 10 |
| UPDATE, DELETE and data integrity | 5 |
| Transactions and seat management | 5 |
| Views, Indexes and Final Reports | 10 |
| **Total** | **100** |

### Evaluation Criteria

শুধু query লিখতে পারলেই হবে না। তোমাকে বুঝতে হবে:

- কেন Primary Key প্রয়োজন?
- কেন Foreign Key ব্যবহার করা হয়েছে?
- Many-to-Many relationship কীভাবে Junction Table দিয়ে তৈরি হলো?
- `INNER JOIN` ও `LEFT JOIN`-এর ফলাফলে পার্থক্য কী?
- `WHERE` এবং `HAVING` কখন ব্যবহার করতে হয়?
- `EXISTS` ও `IN` কোন পরিস্থিতিতে কাজে লাগে?
- Transaction ব্যর্থ হলে `ROLLBACK` কেন দরকার?
- Concurrent enrollment-এর সময় race condition কীভাবে হতে পারে?
- Index query performance-এ কীভাবে প্রভাব ফেলে?

---

## 20. Project Rules and Best Practices

1. **আগে design, পরে query:** Relationship না বুঝে সরাসরি Table তৈরি শুরু করবে না।
2. **Primary Key:** প্রতিটি Table-এ সঠিক Primary Key থাকতে হবে।
3. **Foreign Key:** Related Table-এর data reference করার জন্য Foreign Key ব্যবহার করবে।
4. **Data types:** অর্থের জন্য `NUMERIC(10,2)` ব্যবহার করবে; floating-point type ব্যবহার করবে না।
5. **Constraints:** Application code-এর পাশাপাশি database level-এও data integrity নিশ্চিত করবে।
6. **Parameterized queries:** Node.js `pg` ব্যবহার করলে user input সরাসরি SQL string-এর সঙ্গে concatenate করবে না। `$1`, `$2` placeholders ব্যবহার করবে।
7. **Transaction:** একাধিক operation একসঙ্গে সফল হওয়া জরুরি হলে Transaction ব্যবহার করবে।
8. **Deletion:** Academic এবং Payment history অকারণে delete করবে না।
9. **Index:** সব column-এ Index তৈরি করবে না; query pattern দেখে Index নির্বাচন করবে।
10. **Readable SQL:** Table alias, indentation এবং meaningful column alias ব্যবহার করবে।
11. **Test cases:** শুধু successful query নয়, invalid data দিয়েও constraints পরীক্ষা করবে।
12. **Understand, don't copy:** প্রতিটি query কীভাবে কাজ করছে তা নিজের ভাষায় ব্যাখ্যা করতে পারবে।

### Node.js Parameterized Query Example

পরবর্তীতে Express এবং `pg` ব্যবহার করে এই Database-এর সঙ্গে API তৈরি করলে user input এভাবে পাঠাবে:

```ts
const result = await pool.query(
  "SELECT * FROM students WHERE email = $1",
  [email]
);
```

User input-কে সরাসরি SQL string-এর সঙ্গে যুক্ত করবে না।

---

## 21. Common Mistakes to Avoid

### 1. Parent Table-এর আগে Child Table-এ Data Insert

Foreign Key থাকা Table-এ insert করার আগে referenced parent record থাকতে হবে।

**সঠিক insert order:**

1. `departments`
2. `students` এবং `instructors`
3. `courses`
4. `enrollments`
5. `payments`

### 2. Duplicate Enrollment

একই Student একই Course-এ একাধিকবার Enroll করতে না পারে, তাই composite `UNIQUE(student_id, course_id)` constraint প্রয়োজন।

### 3. Payment Amount-কে সরাসরি Revenue ধরা

সব Payment collected নয়। শুধু `completed` Payment-এর amount যোগ করলে collected revenue পাওয়া যাবে।

### 4. LEFT JOIN-এর পরে ভুল COUNT

Student-এর Enrollment না থাকলেও Student-কে result-এ রাখতে চাইলে `LEFT JOIN` ব্যবহার করতে হবে। Related row গণনার সময় `COUNT(enrollments.enrollment_id)` এবং `COUNT(*)`-এর পার্থক্য বুঝতে হবে।

### 5. GROUP BY ভুল ব্যবহার

SELECT-এর মধ্যে non-aggregated column থাকলে PostgreSQL-এর grouping rules মেনে চলতে হবে।

### 6. Seat Availability ভুল গণনা

Course-এর সব Enrollment গণনা করলেই current occupied seat পাওয়া যাবে না। এখানে শুধু `status = 'enrolled'` এমন Enrollment count করতে হবে।

### 7. Transaction-এ COMMIT/ROLLBACK ভুলে যাওয়া

Transaction শুরু করলে কাজ শেষে সফলতার ভিত্তিতে `COMMIT` অথবা `ROLLBACK` দিতে হবে।

### 8. অকারণে Index তৈরি করা

Index read query দ্রুত করতে পারে, কিন্তু storage নেয় এবং data modification-এর অতিরিক্ত কাজ তৈরি করে। Query pattern ও execution plan দেখে Index তৈরি করবে।

---

## 22. Completion Checklist

প্রতিটি Mission সম্পন্ন হলে checkbox-এ tick দেবে।

### Database Design

- [ ] Database তৈরি করেছি।
- [ ] ৬টি Table তৈরি করেছি।
- [ ] Primary Key এবং Foreign Key তৈরি করেছি।
- [ ] `NOT NULL`, `UNIQUE`, `CHECK`, `DEFAULT` constraints যোগ করেছি।
- [ ] Composite UNIQUE constraint তৈরি করেছি।
- [ ] Relationship যাচাই করেছি।

### Data Insertion

- [ ] ৫টি Department insert করেছি।
- [ ] ২০টি Student insert করেছি।
- [ ] ৮টি Instructor insert করেছি।
- [ ] ১২টি Course insert করেছি।
- [ ] ৩০টি Enrollment insert করেছি।
- [ ] ৪০টি Payment insert করেছি।
- [ ] Invalid data দিয়ে constraints test করেছি।

### Query Practice

- [ ] Filtering এবং Sorting সম্পন্ন করেছি।
- [ ] JOIN queries সম্পন্ন করেছি।
- [ ] Aggregate Reports তৈরি করেছি।
- [ ] Subqueries practice করেছি।
- [ ] CASE expressions ব্যবহার করেছি।
- [ ] UPDATE এবং DELETE test করেছি।
- [ ] Transaction এবং Rollback test করেছি।
- [ ] Views তৈরি করেছি।
- [ ] Index তৈরি এবং query plan তুলনা করেছি।
- [ ] Final Management Reports তৈরি করেছি।

### Submission

- [ ] SQL files সঠিক folder-এ রেখেছি।
- [ ] Query result screenshots সংরক্ষণ করেছি।
- [ ] README update করেছি।
- [ ] GitHub repository-তে push করেছি।

---

## Final Note

এই Project-এর উদ্দেশ্য শুধু SQL syntax শেখা নয়; বরং একটি বাস্তবসম্মত relational database কীভাবে design, maintain, query এবং protect করতে হয় তা শেখা।

সব Mission একসঙ্গে করার চেষ্টা করবে না। একবারে একটি Mission সম্পন্ন করো। প্রতিটি query লেখার আগে নিজেকে প্রশ্ন করো:

1. এই query দিয়ে আমি কোন business problem solve করছি?
2. কোন Table থেকে data লাগবে?
3. Table-গুলোর মধ্যে relationship কী?
4. কোন constraint data-কে ভুল হওয়া থেকে রক্ষা করছে?
5. Query-এর result প্রত্যাশা অনুযায়ী এসেছে কি না?

**নিজে query লেখো, result যাচাই করো, ভুল হলে কারণ খুঁজে বের করো। এভাবেই Database Engineering-এর ভিত্তি শক্ত হবে।**
=======
# PostgreSQL Essentials — Beginner to Intermediate Guide

> **বিষয়:** `COALESCE`, `LIMIT & OFFSET Pagination`, `UPDATE`, `DELETE`, `GROUP BY` এবং `FOREIGN KEY`  
> **ভাষা:** বাংলা  
> **উদ্দেশ্য:** PostgreSQL-এর এই বিষয়গুলো কেন, কখন এবং কীভাবে ব্যবহার করতে হয়—বাস্তব উদাহরণসহ শেখা।

---

## সূচিপত্র

1. [শুরু করার আগে](#শুরু-করার-আগে)
2. [NULL Handling এবং COALESCE()](#1-null-handling-এবং-coalesce)
3. [LIMIT, OFFSET এবং Pagination](#2-limit-offset-এবং-pagination)
4. [Updating Data — UPDATE](#3-updating-data--update)
5. [Deleting Data — DELETE, TRUNCATE এবং DROP](#4-deleting-data--delete-truncate-এবং-drop)
6. [GROUP BY এবং Aggregate Functions](#5-group-by-এবং-aggregate-functions)
7. [Foreign Key এবং Table Relationships](#6-foreign-key-এবং-table-relationships)
8. [একটি বাস্তব Online Bookstore উদাহরণ](#7-একটি-বাস্তব-online-bookstore-উদাহরণ)
9. [গুরুত্বপূর্ণ Common Mistakes](#8-গুরুত্বপূর্ণ-common-mistakes)
10. [দ্রুত Revision Cheat Sheet](#9-দ্রুত-revision-cheat-sheet)
11. [Practice Assignment](#10-practice-assignment)

---

# শুরু করার আগে

এই নোট বুঝতে নিচের SQL বিষয়গুলো সম্পর্কে প্রাথমিক ধারণা থাকা ভালো:

- `CREATE TABLE`, `INSERT INTO`, `SELECT`
- `WHERE`, `AND`, `OR`, `IN`, `BETWEEN`
- `ORDER BY`, `ASC`, `DESC`
- Primary Key এবং Basic Table Relationship
- `COMMIT`, `ROLLBACK` এবং Transaction-এর প্রাথমিক ধারণা

## এই নোটে ব্যবহৃত Sample Tables

বিভিন্ন উদাহরণে `students`, `products`, `customers`, `books` এবং `orders` Table ব্যবহার করা হয়েছে। প্রতিটি উদাহরণের পাশে প্রয়োজনীয় Table Structure দেওয়া আছে। কোনো Query চালানোর আগে নিশ্চিত হবে যে সংশ্লিষ্ট Table এবং Column তোমার Database-এ আছে।

**গুরুত্বপূর্ণ নিরাপত্তা অভ্যাস:** `UPDATE` বা `DELETE` চালানোর আগে একই `WHERE` Condition দিয়ে `SELECT` চালিয়ে দেখে নেবে ঠিক কোন Row প্রভাবিত হবে। গুরুত্বপূর্ণ Data পরিবর্তনের ক্ষেত্রে Transaction এবং Backup ব্যবহার করবে।

---

# 1. NULL Handling এবং COALESCE()

## 1.1 NULL কী?

`NULL` বোঝায় কোনো Value অনুপস্থিত, অজানা অথবা নির্ধারিত হয়নি। এটি `0`, Empty String (`''`) কিংবা `FALSE`-এর সমান নয়।

উদাহরণস্বরূপ, একজন Student-এর Phone Number এখনো দেওয়া হয়নি। তার `phone` Column-এ `NULL` থাকতে পারে।

| id | name | phone | marks |
|---:|---|---|---:|
| 1 | Rahim | 01711111111 | 85 |
| 2 | Karim | NULL | 90 |
| 3 | Sakib | 01822222222 | NULL |

### NULL পরীক্ষা করা

NULL-এর সঙ্গে `=` ব্যবহার করে পরীক্ষা করা যায় না। `IS NULL` এবং `IS NOT NULL` ব্যবহার করতে হয়।

```sql
-- যাদের Phone Number নেই
SELECT *
FROM students
WHERE phone IS NULL;

-- যাদের Phone Number আছে
SELECT *
FROM students
WHERE phone IS NOT NULL;
```

নিচের Query ভুল:

```sql
-- ভুল: NULL পরীক্ষা করার নিয়ম এটি নয়
SELECT *
FROM students
WHERE phone = NULL;
```

## 1.2 COALESCE() কী?

`COALESCE()` এক বা একাধিক Expression বাম দিক থেকে ডান দিকে পরীক্ষা করে এবং **প্রথম Non-NULL Value** Return করে। সব Argument NULL হলে Result-ও NULL হবে।

### Syntax

```sql
COALESCE(value_1, value_2, value_3, ...)
```

উদাহরণ:

```sql
SELECT COALESCE(NULL, NULL, 'Hello', 'World') AS result;
```

Result:

```text
 result
--------
 Hello
```

কারণ প্রথম দুটি Value NULL; তৃতীয় Value `Hello` NULL নয়।

## 1.3 Display-এর জন্য Default Value দেখানো

যাদের Phone Number নেই, তাদের `Not Provided` দেখাতে চাই:

```sql
SELECT
    name,
    COALESCE(phone, 'Not Provided') AS phone_number
FROM students;
```

এখানে Database-এর মূল `phone` Value পরিবর্তন হচ্ছে না। শুধু Query Result-এ NULL-এর জায়গায় `Not Provided` দেখানো হচ্ছে।

একাধিক Contact Field থেকে প্রথম পাওয়া তথ্য দেখাতে:

```sql
SELECT
    name,
    COALESCE(email, phone, 'No Contact Information') AS contact_information
FROM students;
```

এখানে অগ্রাধিকার হলো:

1. Email NULL না হলে Email দেখাবে।
2. Email NULL হলে Phone পরীক্ষা করবে।
3. Email ও Phone দুটোই NULL হলে `No Contact Information` দেখাবে।

## 1.4 Numerical Calculation-এ COALESCE()

ধরো, একটি Product-এর Discount NULL হলে Business Rule অনুযায়ী Discount 0 ধরা হবে।

```sql
SELECT
    name,
    price,
    COALESCE(discount, 0) AS discount,
    price - COALESCE(discount, 0) AS final_price
FROM products;
```

যেমন:

| name | price | discount | final_price |
|---|---:|---:|---:|
| Laptop | 50000 | 5000 | 45000 |
| Mobile | 20000 | NULL | 20000 |
| Keyboard | 3000 | 500 | 2500 |

`20000 - NULL` করলে Result NULL হতে পারে। তাই NULL Discount-কে 0 দিয়ে প্রতিস্থাপন করা হয়েছে।

**সতর্কতা:** সব NULL-কে সবসময় 0 ধরা সঠিক নয়। NULL-এর অর্থ এবং Business Rule বুঝে Default Value ঠিক করতে হবে।

## 1.5 Aggregate Function-এর সঙ্গে COALESCE()

কোনো Customer-এর Order না থাকলে `SUM()` NULL Return করতে পারে। Dashboard-এ 0 দেখাতে:

```sql
SELECT
    COALESCE(SUM(total_amount), 0) AS total_sales
FROM orders
WHERE customer_id = 999;
```

এখানে Customer ID 999-এর কোনো Order না থাকলে `total_sales` হবে 0।

মনে রাখবে:

- `SUM(column)` সাধারণত NULL Value বাদ দিয়ে যোগ করে।
- কোনো Non-NULL Value না পেলে `SUM()` NULL Return করে।
- `COUNT(column)` NULL Value গণনা করে না।
- `COUNT(*)` Row গণনা করে।

## 1.6 String Concatenation-এ COALESCE()

কোনো User-এর First Name বা Last Name NULL হলে `||` দিয়ে Concatenate করার Result NULL হতে পারে।

```sql
SELECT
    COALESCE(first_name, '') || ' ' || COALESCE(last_name, '') AS full_name
FROM users;
```

এখানে NULL-এর জায়গায় Empty String ব্যবহার করা হয়েছে।

## 1.7 Data Type-এর বিষয়

`COALESCE()`-এর সব Argument-কে PostgreSQL-কে একটি সামঞ্জস্যপূর্ণ Data Type-এ নিতে হতে হবে।

`age` যদি Integer হয়, তাহলে নিচের Query-তে Type Mismatch হতে পারে:

```sql
-- Type Mismatch হতে পারে
SELECT COALESCE(age, 'Unknown')
FROM students;
```

Display-এর জন্য Integer-কে Text-এ Convert করা যায়:

```sql
SELECT COALESCE(age::TEXT, 'Unknown') AS age
FROM students;
```

এখানে `::TEXT` হলো PostgreSQL Type Casting Syntax।

## 1.8 COALESCE() বনাম CASE

একটি NULL Value-এর বিকল্প দেওয়ার জন্য `COALESCE()` সাধারণত সহজ:

```sql
SELECT COALESCE(phone, 'Not Provided')
FROM students;
```

একই কাজ `CASE` দিয়েও করা যায়:

```sql
SELECT
    CASE
        WHEN phone IS NOT NULL THEN phone
        ELSE 'Not Provided'
    END AS phone
FROM students;
```

- `COALESCE()` একাধিক Value থেকে প্রথম Non-NULL Value বেছে নিতে সুবিধাজনক।
- `CASE` জটিল Conditional Logic তৈরি করতে বেশি Flexible।

---

# 2. LIMIT, OFFSET এবং Pagination

## 2.1 LIMIT কী?

`LIMIT` নির্ধারণ করে Query Result থেকে সর্বোচ্চ কতটি Row Return হবে।

```sql
SELECT *
FROM students
LIMIT 5;
```

এটি সর্বোচ্চ ৫টি Row Return করবে। `LIMIT` কোনো Row Delete করে না এবং Database-এর মূল Data পরিবর্তন করে না।

## 2.2 ORDER BY-এর সঙ্গে LIMIT

শুধু `LIMIT 3` লিখলে কোন ৩টি Row পাওয়া যাবে, তা নিশ্চিতভাবে নির্ধারিত নয়। নির্দিষ্ট ক্রম দরকার হলে `ORDER BY` ব্যবহার করো।

```sql
-- সবচেয়ে বেশি Marks পাওয়া ৩ জন
SELECT *
FROM students
ORDER BY marks DESC, id ASC
LIMIT 3;
```

`marks` সমান হলে `id` দিয়ে দ্বিতীয় Sort Key দেওয়া হয়েছে। Pagination-এর জন্য এমন Stable Ordering গুরুত্বপূর্ণ।

## 2.3 OFFSET কী?

`OFFSET` Result-এর শুরু থেকে নির্দিষ্ট সংখ্যক Row বাদ দেয়।

```sql
SELECT *
FROM students
ORDER BY id ASC
OFFSET 5;
```

এখানে প্রথম ৫টি Row বাদ দিয়ে পরবর্তী Row-গুলো Return হবে।

`LIMIT` এবং `OFFSET` একসঙ্গে:

```sql
SELECT *
FROM students
ORDER BY id ASC
LIMIT 5 OFFSET 5;
```

অর্থাৎ প্রথম ৫টি বাদ দিয়ে পরের সর্বোচ্চ ৫টি Row Return করবে।

## 2.4 Pagination কী?

বড় Dataset-কে ছোট ছোট Page-এ ভাগ করে দেখানোর পদ্ধতি হলো Pagination। যেমন, ১০০ জন Student-কে একসঙ্গে না দেখিয়ে প্রতি Page-এ ১০ জন করে দেখানো।

Pagination-এর দুটি Input:

- `page`: কোন Page দেখাতে হবে।
- `limit`: প্রতি Page-এ কয়টি Row দেখাতে হবে।

### OFFSET Formula

```text
OFFSET = (page - 1) * limit
```

যদি প্রতি Page-এ ১০টি Row থাকে:

| Page | Calculation | OFFSET |
|---:|---|---:|
| 1 | (1 - 1) × 10 | 0 |
| 2 | (2 - 1) × 10 | 10 |
| 3 | (3 - 1) × 10 | 20 |
| 4 | (4 - 1) × 10 | 30 |

Page 2-এর Query:

```sql
SELECT *
FROM students
ORDER BY id ASC
LIMIT 10 OFFSET 10;
```

## 2.5 Backend API-তে Pagination

Express + TypeScript + PostgreSQL API-তে URL এমন হতে পারে:

```http
GET /api/students?page=2&limit=10
```

TypeScript-এ Input Validate এবং OFFSET Calculate:

```ts
const parsedPage = Number(req.query.page) || 1;
const parsedLimit = Number(req.query.limit) || 10;

const page = Math.max(1, Math.floor(parsedPage));
const limit = Math.min(100, Math.max(1, Math.floor(parsedLimit)));
const offset = (page - 1) * limit;
```

এরপর Parameterized Query:

```ts
const result = await pool.query(
  `
  SELECT *
  FROM students
  ORDER BY id ASC
  LIMIT $1 OFFSET $2
  `,
  [limit, offset]
);
```

এখানে `$1` হলো `limit`, `$2` হলো `offset`। Query Value হিসেবে Parameterized Query ব্যবহার করা নিরাপদ অভ্যাস।

## 2.6 Total Page হিসাব করা

মোট Student এবং প্রতি Page-এ কতজন দেখানো হবে তা জানা থাকলে Page সংখ্যা বের করা যায়:

```text
TOTAL PAGES = CEIL(TOTAL ROWS / LIMIT)
```

SQL দিয়ে মোট Row:

```sql
SELECT COUNT(*) AS total_students
FROM students;
```

TypeScript-এ:

```ts
const totalStudents = Number(countResult.rows[0].total_students);
const totalPages = Math.ceil(totalStudents / limit);
```

API Response-এর উদাহরণ:

```json
{
  "success": true,
  "data": [],
  "pagination": {
    "currentPage": 2,
    "limit": 10,
    "totalStudents": 100,
    "totalPages": 10,
    "hasNextPage": true,
    "hasPreviousPage": true
  }
}
```

## 2.7 OFFSET Pagination-এর সীমাবদ্ধতা

বড় OFFSET হলে PostgreSQL-কে অনেক Row অতিক্রম করতে হতে পারে। ফলে বড় Dataset-এ Query ধীর হতে পারে। এর পাশাপাশি Page 1 দেখার পর নতুন Row Insert হলে পরের Page-এর Row অবস্থান বদলাতে পারে।

ছোট ও মাঝারি Dataset-এ `LIMIT + OFFSET` সহজ ও ব্যবহারযোগ্য। বড় বা দ্রুত পরিবর্তনশীল Dataset-এ Keyset Pagination বিবেচনা করা যায়।

### Keyset / Cursor Pagination

ধরো, আগের Page-এর শেষ Student ID 10। পরের Page:

```sql
SELECT *
FROM students
WHERE id > 10
ORDER BY id ASC
LIMIT 10;
```

পরবর্তী Cursor 20 হলে:

```sql
SELECT *
FROM students
WHERE id > 20
ORDER BY id ASC
LIMIT 10;
```

এখানে `id`-এর মতো Unique এবং Indexed Sort Key ব্যবহার করা ভালো। একাধিক Sort Column থাকলে Cursor Condition-ও সেই ক্রম অনুযায়ী তৈরি করতে হয়। Keyset Pagination-এ সরাসরি Page 50-এ যাওয়ার সুবিধা সাধারণত থাকে না।

---

# 3. Updating Data — UPDATE

## 3.1 UPDATE কী?

`UPDATE` দিয়ে Table-এর বিদ্যমান Row-এর এক বা একাধিক Column-এর Value পরিবর্তন করা হয়। নতুন Row যোগ করতে `INSERT`, আর বিদ্যমান Row পরিবর্তন করতে `UPDATE` ব্যবহার করা হয়।

### Syntax

```sql
UPDATE table_name
SET column_name = new_value
WHERE condition;
```

## 3.2 একটি নির্দিষ্ট Row Update

```sql
UPDATE students
SET age = 23
WHERE id = 1;
```

শুধু `id = 1` Student-এর বয়স পরিবর্তন হবে।

পরিবর্তন হয়েছে কি না দেখতে:

```sql
SELECT *
FROM students
WHERE id = 1;
```

## 3.3 একাধিক Column Update

```sql
UPDATE students
SET
    name = 'Rahim Ahmed',
    email = 'rahimahmed@gmail.com',
    age = 24
WHERE id = 1;
```

একটি `UPDATE` Statement দিয়েই একাধিক Column পরিবর্তন করা যায়।

## 3.4 WHERE কেন গুরুত্বপূর্ণ?

নিচের Query-তে `WHERE` নেই:

```sql
UPDATE students
SET marks = 95;
```

এটি `students` Table-এর **সব Row-এর** `marks` 95 করে দেবে। তাই Update-এর আগে Condition যাচাই করতে হবে।

নিরাপদ Workflow:

```sql
-- Step 1: আগে কোন Row প্রভাবিত হবে দেখে নাও
SELECT *
FROM students
WHERE id = 1;

-- Step 2: নিশ্চিত হলে Update করো
UPDATE students
SET marks = 95
WHERE id = 1;
```

## 3.5 Condition দিয়ে UPDATE

### Department অনুযায়ী Marks বাড়ানো

```sql
UPDATE students
SET marks = marks + 5
WHERE department = 'CSE';
```

### AND Condition

```sql
UPDATE students
SET marks = 80
WHERE department = 'CSE'
  AND marks < 80;
```

### IN Condition

```sql
UPDATE students
SET marks = marks + 2
WHERE department IN ('CSE', 'EEE');
```

### NULL Value Update

```sql
UPDATE students
SET marks = 0
WHERE marks IS NULL;
```

NULL-এর সঙ্গে `= NULL` নয়; `IS NULL` ব্যবহার করতে হবে।

## 3.6 Mathematical Operation

Product-এর Price ১০% বাড়াতে:

```sql
UPDATE products
SET price = price * 1.10;
```

একটি Product বিক্রি হলে Stock এক কমাতে:

```sql
UPDATE products
SET stock = stock - 1
WHERE id = 1;
```

নতুন Stock যোগ করতে:

```sql
UPDATE products
SET stock = stock + 20
WHERE id = 1;
```

**বাস্তব সতর্কতা:** Stock কমানোর সময় `stock >= 1`-এর মতো Condition ব্যবহার করা যায়, যাতে Stock Negative না হয়:

```sql
UPDATE products
SET stock = stock - 1
WHERE id = 1
  AND stock >= 1
RETURNING id, name, stock;
```

## 3.7 CASE দিয়ে একাধিক Condition অনুযায়ী Update

Marks অনুযায়ী Grade নির্ধারণ:

```sql
UPDATE students
SET grade = CASE
    WHEN marks >= 80 THEN 'A+'
    WHEN marks >= 70 THEN 'A'
    WHEN marks >= 60 THEN 'A-'
    WHEN marks >= 50 THEN 'B'
    ELSE 'F'
END;
```

এখানে `WHERE` নেই, তাই সব Student-এর Grade নির্ধারণ হবে। শুধু নির্দিষ্ট Student-দের Update করতে চাইলে উপযুক্ত `WHERE` যোগ করতে হবে।

## 3.8 RETURNING Clause

PostgreSQL-এর `RETURNING` Update হওয়া Row একই Query-র Result হিসেবে ফেরত দেয়।

```sql
UPDATE students
SET marks = 95
WHERE id = 1
RETURNING id, name, marks;
```

Backend উদাহরণ:

```ts
const result = await pool.query(
  `
  UPDATE students
  SET marks = $1
  WHERE id = $2
  RETURNING id, name, marks
  `,
  [95, 1]
);

if (result.rowCount === 0) {
  // এই ID-এর Student পাওয়া যায়নি
}
```

## 3.9 UPDATE ... FROM

অন্য Table-এর Data ব্যবহার করে Update করতে PostgreSQL-এ `UPDATE ... FROM` ব্যবহার করা যায়।

```sql
UPDATE students AS s
SET department_name = d.department_name
FROM departments AS d
WHERE s.department_id = d.id;
```

এখানে `students` Update হচ্ছে এবং `departments` থেকে সংশ্লিষ্ট Department Name নেওয়া হচ্ছে। Join Condition সঠিক হতে হবে, নইলে ভুল Row Update হতে পারে। সাধারণ Database Design-এ Department Name আলাদা Table-এ রেখে প্রয়োজনের সময় JOIN করাই সাধারণত ভালো; Duplicate Data অযথা সংরক্ষণ করা উচিত নয়।

## 3.10 Transaction দিয়ে UPDATE নিরাপদ করা

```sql
BEGIN;

UPDATE students
SET marks = 100
WHERE id = 1
RETURNING *;

-- Result যাচাই করে একটি বেছে নাও:
COMMIT;
-- অথবা
ROLLBACK;
```

- `BEGIN`: Transaction শুরু করে।
- `COMMIT`: পরিবর্তন স্থায়ী করে।
- `ROLLBACK`: Commit-এর আগে Transaction-এর পরিবর্তন বাতিল করে।

Transaction খুলে অযথা রেখে দেবে না। কাজ যাচাই করে Commit বা Rollback করবে।

---

# 4. Deleting Data — DELETE, TRUNCATE এবং DROP

## 4.1 DELETE কী?

`DELETE` দিয়ে Table থেকে নির্দিষ্ট Row বা সব Row মুছে ফেলা যায়।

### Syntax

```sql
DELETE FROM table_name
WHERE condition;
```

একটি নির্দিষ্ট Student Delete:

```sql
DELETE FROM students
WHERE id = 1;
```

## 4.2 WHERE ছাড়া DELETE-এর ঝুঁকি

```sql
DELETE FROM students;
```

এখানে `WHERE` নেই, তাই Table-এর **সব Row Delete হবে**। তবে Table-এর Structure থাকবে।

Delete করার আগে একই Condition দিয়ে `SELECT` চালাও:

```sql
SELECT *
FROM students
WHERE id = 1;

DELETE FROM students
WHERE id = 1;
```

## 4.3 বিভিন্ন Condition দিয়ে DELETE

```sql
-- একটি Department-এর সব Student
DELETE FROM students
WHERE department = 'BBA';

-- একাধিক Condition
DELETE FROM students
WHERE department = 'CSE'
  AND marks < 50;

-- একাধিক Department
DELETE FROM students
WHERE department IN ('CSE', 'EEE');

-- NULL Email-যুক্ত Row
DELETE FROM students
WHERE email IS NULL;

-- বয়সের Range
DELETE FROM students
WHERE age BETWEEN 20 AND 25;
```

প্রতিটি Query চালানোর আগে Condition দিয়ে `SELECT` করে নিশ্চিত হও।

## 4.4 DELETE-এর সঙ্গে RETURNING

```sql
DELETE FROM students
WHERE id = 2
RETURNING *;
```

Delete হওয়া Row একই Result-এ পাওয়া যাবে। Backend-এ `RETURNING` এবং `rowCount` দিয়ে Delete হয়েছে কি না জানা যায়:

```ts
const result = await pool.query(
  `DELETE FROM students WHERE id = $1 RETURNING id, name, email`,
  [2]
);

if (result.rowCount === 0) {
  // Student পাওয়া যায়নি
} else {
  // result.rows[0]-এ Delete হওয়া Row পাওয়া যাবে
}
```

## 4.5 Subquery দিয়ে DELETE

ধরো, `student_results` Table-এ যাদের Marks 40-এর নিচে, তাদের `students` Table থেকে Delete করতে হবে:

```sql
DELETE FROM students
WHERE id IN (
    SELECT student_id
    FROM student_results
    WHERE marks < 40
)
RETURNING *;
```

এখানে আগে Subquery থেকে Student ID পাওয়া হয়, তারপর সেই ID-গুলোর Row Delete হয়। Table এবং Column-এর নাম নিজের Schema অনুযায়ী ঠিক করবে।

## 4.6 DELETE ... USING

PostgreSQL-এ অন্য Table-এর সঙ্গে মিলিয়ে Delete করতে `USING` ব্যবহার করা যায়:

```sql
DELETE FROM students AS s
USING departments AS d
WHERE s.department_id = d.id
  AND d.name = 'BBA'
RETURNING s.*;
```

এখানে BBA Department-এর সঙ্গে সম্পর্কিত Student Row Delete হবে। Join Condition অবশ্যই সঠিক হতে হবে।

## 4.7 DELETE, TRUNCATE এবং DROP-এর পার্থক্য

### DELETE

```sql
DELETE FROM students
WHERE id = 1;
```

- নির্দিষ্ট Row Delete করতে পারে।
- `WHERE` ব্যবহার করা যায়।
- Table Structure থাকে।
- `RETURNING` ব্যবহার করা যায়।

সব Row মুছতে:

```sql
DELETE FROM students;
```

### TRUNCATE

```sql
TRUNCATE TABLE students;
```

- Table-এর সব Row একসঙ্গে সরায়।
- `WHERE` ব্যবহার করা যায় না।
- Table Structure থাকে।
- বড় Table-এর সব Row সরাতে সাধারণত কার্যকর।

Identity/Serial Sequence Reset করতে:

```sql
TRUNCATE TABLE students RESTART IDENTITY;
```

Sequence-এর বর্তমান অবস্থান বজায় রাখতে:

```sql
TRUNCATE TABLE students CONTINUE IDENTITY;
```

PostgreSQL-এ `CONTINUE IDENTITY` হলো Default আচরণ।

Foreign Key দিয়ে অন্য Table Reference করলে `TRUNCATE`-এর জন্য সেই সম্পর্কের নিয়ম বিবেচনা করতে হবে। প্রয়োজনে `CASCADE` দিয়ে অন্য Table-ও Truncate করা যায়, কিন্তু এটি অত্যন্ত সতর্কতার সঙ্গে ব্যবহার করতে হবে।

### DROP

```sql
DROP TABLE students;
```

- সম্পূর্ণ Table সরিয়ে দেয়।
- Table-এর Data এবং Structure দুটোই চলে যায়।
- সাধারণত Column, Constraint এবং Table-সংশ্লিষ্ট Object-ও সরানো হয়।

### তুলনা

| বিষয় | DELETE | TRUNCATE | DROP |
|---|---|---|---|
| নির্দিষ্ট Row মুছতে পারে | হ্যাঁ | না | না |
| সব Row সরায় | হ্যাঁ | হ্যাঁ | হ্যাঁ |
| Table Structure থাকে | হ্যাঁ | হ্যাঁ | না |
| WHERE ব্যবহার | হ্যাঁ | না | না |
| RETURNING | হ্যাঁ | না | না |
| মূল উদ্দেশ্য | নির্দিষ্ট/সব Row মুছা | সব Row দ্রুত সরানো | Table সরানো |

## 4.8 Soft Delete বনাম Hard Delete

### Hard Delete

```sql
DELETE FROM articles
WHERE id = 10;
```

Row সত্যিকার অর্থে Table থেকে মুছে যায়।

### Soft Delete

Soft Delete-এ Row সরানো হয় না; বরং Deleted হিসেবে চিহ্নিত করা হয়।

```sql
CREATE TABLE articles (
    id SERIAL PRIMARY KEY,
    title VARCHAR(200),
    content TEXT,
    is_deleted BOOLEAN NOT NULL DEFAULT FALSE,
    deleted_at TIMESTAMPTZ
);
```

Soft Delete:

```sql
UPDATE articles
SET
    is_deleted = TRUE,
    deleted_at = CURRENT_TIMESTAMP
WHERE id = 10;
```

শুধু Active Article দেখাতে:

```sql
SELECT *
FROM articles
WHERE is_deleted = FALSE;
```

Restore করতে:

```sql
UPDATE articles
SET
    is_deleted = FALSE,
    deleted_at = NULL
WHERE id = 10;
```

Soft Delete ব্যবহার করলে সব Read Query-তে Deleted Row বাদ দেওয়ার নিয়ম রাখতে হবে। Privacy বা আইনগত Data Erasure-এর জন্য Soft Delete যথেষ্ট নাও হতে পারে।

## 4.9 Transaction দিয়ে DELETE

```sql
BEGIN;

DELETE FROM students
WHERE department = 'CSE'
RETURNING *;

-- Delete হওয়া Row যাচাই করে:
COMMIT;
-- অথবা ভুল হলে:
ROLLBACK;
```

`COMMIT` করার পরে সাধারণ `ROLLBACK` দিয়ে আগের Data ফেরত আনা যায় না। তাই গুরুত্বপূর্ণ Database-এর Backup ও Recovery ব্যবস্থা থাকতে হবে।

---

# 5. GROUP BY এবং Aggregate Functions

## 5.1 GROUP BY কী?

`GROUP BY` একই Column Value-যুক্ত Row-গুলোকে Group করে। সাধারণত প্রতিটি Group-এর Summary বের করার জন্য Aggregate Function ব্যবহার করা হয়।

উদাহরণ: Student-দের Department অনুযায়ী ভাগ করে প্রতিটি Department-এ কতজন Student আছে তা বের করা।

### Syntax

```sql
SELECT
    group_column,
    AGGREGATE_FUNCTION(column_name)
FROM table_name
GROUP BY group_column;
```

## 5.2 Aggregate Functions

| Function | কাজ |
|---|---|
| `COUNT(*)` | মোট Row গণনা করে |
| `COUNT(column)` | Column-এর Non-NULL Value গণনা করে |
| `SUM(column)` | Non-NULL সংখ্যার যোগফল |
| `AVG(column)` | Non-NULL সংখ্যার গড় |
| `MAX(column)` | সর্বোচ্চ Value |
| `MIN(column)` | সর্বনিম্ন Value |

## 5.3 Basic GROUP BY

```sql
SELECT
    department,
    COUNT(*) AS total_students
FROM students
GROUP BY department;
```

সম্ভাব্য Result:

| department | total_students |
|---|---:|
| CSE | 4 |
| EEE | 2 |
| BBA | 2 |

একই Department-এর Student-রা এক Group-এ এসেছে এবং `COUNT(*)` সেই Group-এর Row গণনা করেছে।

## 5.4 একাধিক Aggregate Function

```sql
SELECT
    department,
    COUNT(*) AS total_students,
    SUM(marks) AS total_marks,
    ROUND(AVG(marks), 2) AS average_marks,
    MAX(marks) AS highest_marks,
    MIN(marks) AS lowest_marks
FROM students
GROUP BY department;
```

একটি Query-তেই প্রতিটি Department-এর Student সংখ্যা, মোট Marks, Average, Highest এবং Lowest Marks পাওয়া যায়।

## 5.5 একাধিক Column দিয়ে GROUP BY

ধরো, `students` Table-এ `gender` Column-ও আছে। Department এবং Gender অনুযায়ী Student সংখ্যা:

```sql
SELECT
    department,
    gender,
    COUNT(*) AS total_students
FROM students
GROUP BY department, gender;
```

এখানে প্রতিটি `department + gender` Combination একটি Group। যেমন CSE/Male এবং CSE/Female আলাদা Group হবে।

## 5.6 WHERE এবং GROUP BY

`WHERE` Group তৈরি হওয়ার **আগে** Row Filter করে।

```sql
SELECT
    department,
    COUNT(*) AS total_students,
    AVG(marks) AS average_marks
FROM students
WHERE age >= 20
GROUP BY department;
```

এখানে প্রথমে বয়স ২০ বা তার বেশি এমন Row নেওয়া হয়, তারপর Department অনুযায়ী Group করা হয়।

## 5.7 HAVING কী?

`HAVING` Group তৈরি হওয়ার **পরে** Aggregate Result-এর ভিত্তিতে Group Filter করে।

যেসব Department-এর Average Marks 85-এর বেশি:

```sql
SELECT
    department,
    ROUND(AVG(marks), 2) AS average_marks
FROM students
GROUP BY department
HAVING AVG(marks) > 85;
```

যেসব Department-এ কমপক্ষে 3 জন Student আছে:

```sql
SELECT
    department,
    COUNT(*) AS total_students
FROM students
GROUP BY department
HAVING COUNT(*) >= 3;
```

### WHERE বনাম HAVING

| বিষয় | WHERE | HAVING |
|---|---|---|
| Filter করে | Individual Row | Group |
| Logical Processing | GROUP BY-এর আগে | GROUP BY-এর পরে |
| Aggregate Condition | সরাসরি ব্যবহার করা যায় না | ব্যবহার করা যায় |
| উদাহরণ | `WHERE age >= 20` | `HAVING COUNT(*) > 2` |

একই Query-তে দুটো ব্যবহার করা যায়:

```sql
SELECT
    department,
    COUNT(*) AS total_students
FROM students
WHERE department IN ('CSE', 'EEE')
GROUP BY department
HAVING COUNT(*) > 1;
```

## 5.8 GROUP BY-এর সঙ্গে ORDER BY এবং LIMIT

```sql
SELECT
    department,
    ROUND(AVG(marks), 2) AS average_marks
FROM students
GROUP BY department
ORDER BY average_marks DESC
LIMIT 2;
```

এখানে Group করার পরে Average Marks অনুযায়ী বড় থেকে ছোট সাজিয়ে প্রথম ২টি Group দেখানো হচ্ছে।

`GROUP BY` নিজে Result-এর Sorting Order নিশ্চিত করে না। Sorting দরকার হলে `ORDER BY` ব্যবহার করতে হবে।

## 5.9 GROUP BY এবং NULL

একটি Group Column-এ একাধিক NULL থাকলে PostgreSQL সেগুলোকে একটি Group হিসেবে একত্রিত করে।

```sql
SELECT
    department,
    COUNT(*) AS total_students
FROM students
GROUP BY department;
```

NULL-এর জায়গায় পরিচিত Label দেখাতে:

```sql
SELECT
    COALESCE(department, 'Unknown Department') AS department,
    COUNT(*) AS total_students
FROM students
GROUP BY COALESCE(department, 'Unknown Department');
```

## 5.10 JOIN + GROUP BY

প্রতিটি Customer কতটি Order করেছে এবং মোট কত খরচ করেছে:

```sql
SELECT
    c.customer_id,
    c.first_name,
    COUNT(o.order_id) AS total_orders,
    COALESCE(SUM(o.total_amount), 0) AS total_spent
FROM customers AS c
LEFT JOIN orders AS o
    ON c.customer_id = o.customer_id
GROUP BY
    c.customer_id,
    c.first_name
ORDER BY total_spent DESC;
```

এখানে:

- `LEFT JOIN` সব Customer-কে রাখে, Order না থাকলেও।
- `COUNT(o.order_id)` শুধু বাস্তব Order গণনা করে; `COUNT(*)` ব্যবহার করলে Order না থাকা Customer-এর জন্য LEFT JOIN-এর তৈরি করা Row-টিও গণনা হতে পারত।
- `COALESCE(SUM(...), 0)` Order না থাকলে Spending 0 দেখায়।

## 5.11 CASE + GROUP BY

Pass এবং Fail অনুযায়ী Student গণনা:

```sql
SELECT
    CASE
        WHEN marks >= 40 THEN 'Pass'
        ELSE 'Fail'
    END AS result,
    COUNT(*) AS total_students
FROM students
GROUP BY
    CASE
        WHEN marks >= 40 THEN 'Pass'
        ELSE 'Fail'
    END;
```

এখানে `CASE` প্রতিটি Row-কে Pass বা Fail Category-তে রাখে, তারপর `GROUP BY` Category অনুযায়ী গণনা করে।

## 5.12 GROUP BY-এ Common Rule

`SELECT`-এ সাধারণত থাকা প্রতিটি Non-Aggregated Column-কে `GROUP BY`-তে রাখতে হয়।

ভুল/অস্পষ্ট Query:

```sql
SELECT department, name, COUNT(*)
FROM students
GROUP BY department;
```

একটি Department-এ অনেক Student থাকতে পারে; তাই ওই Group থেকে কোন `name` দেখাবে তা অস্পষ্ট।

সঠিক Summary Query:

```sql
SELECT department, COUNT(*)
FROM students
GROUP BY department;
```

অথবা আলাদা Student অনুযায়ী Group করতে:

```sql
SELECT department, name, COUNT(*)
FROM students
GROUP BY department, name;
```

---

# 6. Foreign Key এবং Table Relationships

## 6.1 Foreign Key কী?

Foreign Key হলো একটি Table-এর এক বা একাধিক Column, যা অন্য Table-এর `PRIMARY KEY` অথবা `UNIQUE` Key-কে Reference করে। এটি Table-এর মধ্যে সম্পর্ক তৈরি করে এবং Referential Integrity বজায় রাখতে সাহায্য করে।

উদাহরণ:

**departments**

| id (PK) | department_name |
|---:|---|
| 1 | CSE |
| 2 | EEE |
| 3 | BBA |

**students**

| id (PK) | name | department_id (FK) |
|---:|---|---:|
| 1 | Rahim | 1 |
| 2 | Karim | 2 |
| 3 | Sakib | 1 |

`students.department_id` হলো Foreign Key এবং এটি `departments.id`-কে Reference করে।

- Parent Table: `departments`
- Child Table: `students`

## 6.2 Primary Key বনাম Foreign Key

| বিষয় | Primary Key | Foreign Key |
|---|---|---|
| মূল কাজ | Row Uniqueভাবে শনাক্ত করা | অন্য Table-এর Key Reference করা |
| Duplicate | হতে পারে না | হতে পারে |
| NULL | হতে পারে না | Column nullable হলে হতে পারে |
| একটি Table-এ | একটি PK Constraint | একাধিক FK Constraint থাকতে পারে |

একই Department-এর অধীনে একাধিক Student থাকতে পারে। তাই Child Table-এ একই `department_id` বারবার থাকা স্বাভাবিক।

## 6.3 Foreign Key তৈরি করা

### Step 1: Parent Table আগে তৈরি করো

```sql
CREATE TABLE departments (
    id SERIAL PRIMARY KEY,
    department_name VARCHAR(100) NOT NULL UNIQUE
);
```

### Step 2: Child Table তৈরি করে FK যোগ করো

```sql
CREATE TABLE students (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE,
    age INT,
    department_id INT,

    CONSTRAINT fk_student_department
        FOREIGN KEY (department_id)
        REFERENCES departments(id)
);
```

`departments` আগে তৈরি করা হয়েছে, কারণ `students` Table-এর Foreign Key সেটিকে Reference করছে।

## 6.4 Parent Data আগে Insert করা

```sql
INSERT INTO departments (department_name)
VALUES ('CSE'), ('EEE'), ('BBA');
```

তারপর Student:

```sql
INSERT INTO students (name, email, age, department_id)
VALUES
('Rahim', 'rahim@gmail.com', 22, 1),
('Karim', 'karim@gmail.com', 23, 2),
('Sakib', 'sakib@gmail.com', 21, 1);
```

## 6.5 Invalid Reference আটকানো

```sql
INSERT INTO students (name, email, age, department_id)
VALUES ('Fahim', 'fahim@gmail.com', 22, 100);
```

Parent Table-এ `id = 100` না থাকলে PostgreSQL Foreign Key Violation Error দেবে। ফলে এমন Department-এর Student তৈরি হবে না, যেটি Database-এ নেই।

এটাই Referential Integrity।

## 6.6 Foreign Key কি NULL হতে পারে?

হ্যাঁ। Foreign Key Column-এ `NOT NULL` না থাকলে NULL রাখা যায়:

```sql
INSERT INTO students (name, email, age, department_id)
VALUES ('Imran', 'imran@gmail.com', 21, NULL);
```

Student-এর Department বাধ্যতামূলক হলে:

```sql
department_id INT NOT NULL REFERENCES departments(id)
```

Foreign Key নিজে NULL আটকায় না; `NOT NULL` Constraint আলাদাভাবে দিতে হয়।

## 6.7 ON DELETE Actions

Parent Row Delete হলে Child Row-এর কী হবে, তা Foreign Key-তে `ON DELETE` দিয়ে নির্ধারণ করা যায়।

### CASCADE

Parent Delete হলে সম্পর্কিত Child Row-ও Delete হবে।

```sql
FOREIGN KEY (department_id)
REFERENCES departments(id)
ON DELETE CASCADE
```

### SET NULL

Parent Delete হলে Child Row থাকবে, শুধু FK NULL হবে। Column-টি NULL গ্রহণ করতে সক্ষম হতে হবে।

```sql
FOREIGN KEY (department_id)
REFERENCES departments(id)
ON DELETE SET NULL
```

### SET DEFAULT

Parent Delete হলে Child FK Column-এর Default Value বসবে। Default Value-টিও অবশ্যই Parent Table-এ বৈধ Key হতে হবে; নইলে Constraint Violation হবে।

```sql
department_id INT DEFAULT 4,
FOREIGN KEY (department_id)
REFERENCES departments(id)
ON DELETE SET DEFAULT
```

### RESTRICT

সংশ্লিষ্ট Child Row থাকলে Parent Delete করতে বাধা দেয়।

```sql
FOREIGN KEY (department_id)
REFERENCES departments(id)
ON DELETE RESTRICT
```

### NO ACTION

এটিও Reference থাকা অবস্থায় Parent Delete আটকায়। PostgreSQL-এ এটি Default আচরণ। Deferrable Constraint ব্যবহার করলে Check কখন হবে, সে বিষয়ে `NO ACTION` এবং `RESTRICT`-এর পার্থক্য আছে।

| Action | Parent Delete হলে |
|---|---|
| `CASCADE` | Child Row-ও Delete |
| `SET NULL` | Child FK NULL |
| `SET DEFAULT` | Child FK Default Value |
| `RESTRICT` | Delete আটকায় |
| `NO ACTION` | Constraint Check-এ Reference থাকলে Delete আটকায় |

**সতর্কতা:** `CASCADE` শক্তিশালী Option। Parent Delete করলে অনেক Child Row-ও মুছে যেতে পারে। Business Rule না বুঝে এটি ব্যবহার করবে না।

## 6.8 ON UPDATE

Parent Key পরিবর্তন হলে Child Foreign Key-তেও পরিবর্তন করতে চাইলে `ON UPDATE CASCADE` ব্যবহার করা যায়।

```sql
FOREIGN KEY (department_id)
REFERENCES departments(id)
ON UPDATE CASCADE
```

এতে Parent Key পরিবর্তন হলে সংশ্লিষ্ট Child FK Value-ও Update হবে। তবে সাধারণত Primary Key স্থায়ী রাখাই ভালো Design Practice।

## 6.9 JOIN দিয়ে সম্পর্কিত Data দেখা

```sql
SELECT
    s.id,
    s.name,
    d.department_name
FROM students AS s
INNER JOIN departments AS d
    ON s.department_id = d.id;
```

Foreign Key সম্পর্ক বজায় রাখে; `JOIN` সেই সম্পর্ক ব্যবহার করে একাধিক Table-এর Data একসঙ্গে দেখায়। Foreign Key থাকলেই JOIN করা বাধ্যতামূলক নয়, আবার FK Constraint ছাড়াও একই ধরনের Column দিয়ে JOIN লেখা যায়। তবে Constraint না থাকলে Database Reference-এর সঠিকতা নিজে নিশ্চিত করতে পারে না।

## 6.10 Relationship-এর ধরন

### One-to-One (1:1)

একটি User-এর সর্বোচ্চ একটি Profile। Foreign Key-এর সঙ্গে `UNIQUE` দিতে হয়:

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

CREATE TABLE profiles (
    id SERIAL PRIMARY KEY,
    user_id INT UNIQUE NOT NULL REFERENCES users(id),
    bio TEXT
);
```

শুধু Foreign Key দিলেই One-to-One হয় না; `UNIQUE` দরকার।

### One-to-Many (1:N)

একটি Department-এর অধীনে অনেক Student। Foreign Key থাকে Many/Child Side-এ:

```sql
CREATE TABLE departments (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

CREATE TABLE students (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    department_id INT REFERENCES departments(id)
);
```

### Many-to-Many (M:N)

একজন Student একাধিক Course নিতে পারে এবং একটি Course-এ একাধিক Student থাকতে পারে। এ ক্ষেত্রে Junction Table লাগে:

```sql
CREATE TABLE students (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

CREATE TABLE courses (
    id SERIAL PRIMARY KEY,
    title VARCHAR(100) NOT NULL
);

CREATE TABLE enrollments (
    student_id INT REFERENCES students(id),
    course_id INT REFERENCES courses(id),
    enrolled_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (student_id, course_id)
);
```

এখানে:

- `enrollments.student_id` → `students.id`-কে Reference করে।
- `enrollments.course_id` → `courses.id`-কে Reference করে।
- Composite Primary Key একই Student-কে একই Course-এ Duplicate Enrollment করা থেকে আটকায়।

## 6.11 Existing Table-এ Foreign Key যোগ করা

```sql
ALTER TABLE students
ADD CONSTRAINT fk_students_department
FOREIGN KEY (department_id)
REFERENCES departments(id);
```

যদি Existing Data-তে এমন `department_id` থাকে, যার Parent Row নেই, তাহলে Constraint যোগ করা ব্যর্থ হবে। আগে Invalid Data সংশোধন করতে হবে।

Constraint সরাতে:

```sql
ALTER TABLE students
DROP CONSTRAINT fk_students_department;
```

এতে শুধু Constraint সরবে, Column নয়।

## 6.12 Foreign Key Column-এ Index

PostgreSQL Parent Table-এর Referenced Primary Key/Unique Key-এর জন্য Unique Index রাখে। কিন্তু Child Table-এর Foreign Key Column-এ PostgreSQL স্বয়ংক্রিয়ভাবে Index তৈরি করে না।

যদি `department_id` দিয়ে প্রায়ই Search বা JOIN করা হয়, Index উপকারী হতে পারে:

```sql
CREATE INDEX idx_students_department_id
ON students(department_id);
```

Index Query দ্রুত করতে সাহায্য করতে পারে, তবে Insert/Update/Delete-এর সময় অতিরিক্ত কাজও তৈরি করে। Workload বুঝে Index তৈরি করবে।

## 6.13 Foreign Key Constraint খুঁজে দেখা

```sql
SELECT
    tc.constraint_name,
    tc.table_name,
    kcu.column_name,
    ccu.table_name AS referenced_table,
    ccu.column_name AS referenced_column
FROM information_schema.table_constraints AS tc
JOIN information_schema.key_column_usage AS kcu
    ON tc.constraint_name = kcu.constraint_name
   AND tc.constraint_schema = kcu.constraint_schema
JOIN information_schema.constraint_column_usage AS ccu
    ON ccu.constraint_name = tc.constraint_name
   AND ccu.constraint_schema = tc.constraint_schema
WHERE tc.constraint_type = 'FOREIGN KEY'
  AND tc.table_name = 'students';
```

এটি `students` Table-এর Foreign Key এবং সেগুলো কোন Table/Column-কে Reference করছে তা দেখাতে সাহায্য করবে।

---

# 7. একটি বাস্তব Online Bookstore উদাহরণ

এখন Foreign Key, JOIN এবং GROUP BY-কে একসঙ্গে একটি Online Bookstore-এর Schema-তে দেখা যাক। এখানে একটি Order-এর মধ্যে একাধিক Book থাকতে পারে, তাই `orders` এবং `order_items` আলাদা রাখা হয়েছে।

## 7.1 Schema তৈরি

```sql
CREATE TABLE customers (
    customer_id SERIAL PRIMARY KEY,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100),
    email VARCHAR(150) UNIQUE NOT NULL,
    country VARCHAR(100)
);

CREATE TABLE books (
    book_id SERIAL PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    author VARCHAR(150),
    genre VARCHAR(80),
    price NUMERIC(10, 2) NOT NULL CHECK (price >= 0),
    stock_quantity INT NOT NULL DEFAULT 0 CHECK (stock_quantity >= 0)
);

CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    customer_id INT NOT NULL REFERENCES customers(customer_id),
    order_date TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    status VARCHAR(30) NOT NULL DEFAULT 'pending'
);

CREATE TABLE order_items (
    order_item_id SERIAL PRIMARY KEY,
    order_id INT NOT NULL REFERENCES orders(order_id) ON DELETE CASCADE,
    book_id INT NOT NULL REFERENCES books(book_id),
    quantity INT NOT NULL CHECK (quantity > 0),
    unit_price NUMERIC(10, 2) NOT NULL CHECK (unit_price >= 0),
    UNIQUE (order_id, book_id)
);
```

এই Design-এ:

- একজন Customer-এর অনেক Order থাকতে পারে।
- একটি Order-এর অনেক Order Item থাকতে পারে।
- একটি Book অনেক Order Item-এ থাকতে পারে।
- `order_items` হলো Order এবং Books-এর মধ্যবর্তী Junction-ধরনের Table।
- `unit_price` Order-এর সময়কার Book Price সংরক্ষণ করে, যাতে পরে Book-এর বর্তমান Price বদলালেও পুরোনো Order-এর হিসাব না বদলায়।

## 7.2 প্রতিটি Customer-এর Order সংখ্যা ও মোট Spending

```sql
SELECT
    c.customer_id,
    c.first_name,
    COUNT(DISTINCT o.order_id) AS total_orders,
    COALESCE(SUM(oi.quantity * oi.unit_price), 0) AS total_spent
FROM customers AS c
LEFT JOIN orders AS o
    ON o.customer_id = c.customer_id
LEFT JOIN order_items AS oi
    ON oi.order_id = o.order_id
GROUP BY
    c.customer_id,
    c.first_name
ORDER BY total_spent DESC;
```

এখানে Customer-এর Order না থাকলেও `LEFT JOIN` তাকে রাখে। `COALESCE()` Spending 0 দেখায়। `COUNT(DISTINCT o.order_id)` ব্যবহার করা হয়েছে, কারণ একটি Order-এ একাধিক Item থাকলে সাধারণ `COUNT(o.order_id)` একই Order-কে একাধিকবার গণনা করতে পারে।

## 7.3 Genre অনুযায়ী Book সংখ্যা ও গড় Price

```sql
SELECT
    genre,
    COUNT(*) AS total_books,
    ROUND(AVG(price), 2) AS average_price,
    MIN(price) AS lowest_price,
    MAX(price) AS highest_price
FROM books
GROUP BY genre
ORDER BY average_price DESC;
```

## 7.4 সবচেয়ে বেশি বিক্রি হওয়া Book

```sql
SELECT
    b.book_id,
    b.title,
    SUM(oi.quantity) AS units_sold
FROM books AS b
JOIN order_items AS oi
    ON oi.book_id = b.book_id
GROUP BY b.book_id, b.title
ORDER BY units_sold DESC
LIMIT 10;
```

## 7.5 Pagination দিয়ে Order List

```sql
SELECT
    o.order_id,
    c.first_name,
    o.order_date,
    o.status
FROM orders AS o
JOIN customers AS c
    ON c.customer_id = o.customer_id
ORDER BY o.order_date DESC, o.order_id DESC
LIMIT 10 OFFSET 0;
```

পরবর্তী Page-এর জন্য `OFFSET` 10, তার পরের Page-এর জন্য 20 হবে।

---

# 8. গুরুত্বপূর্ণ Common Mistakes

| ভুল | সঠিক ধারণা |
|---|---|
| `column = NULL` | `column IS NULL` ব্যবহার করতে হবে |
| `COALESCE()` Database-এর Data Update করে মনে করা | এটি শুধু Query Result-এ বিকল্প Value দেখায় |
| সব NULL-কে 0 ধরা | Business Rule অনুযায়ী Default Value ঠিক করতে হবে |
| `LIMIT`-এর সঙ্গে Ordering না দেওয়া | Stable Pagination-এর জন্য `ORDER BY` ব্যবহার করতে হবে |
| Pagination Offset ভুল হিসাব করা | `(page - 1) * limit` |
| `UPDATE`-এ ভুলে WHERE বাদ দেওয়া | Update-এর আগে SELECT দিয়ে Row যাচাই করতে হবে |
| `DELETE`-এ ভুলে WHERE বাদ দেওয়া | Delete-এর আগে SELECT দিয়ে Row যাচাই করতে হবে |
| `DELETE`, `TRUNCATE`, `DROP` একই মনে করা | এদের কাজ আলাদা |
| Aggregate Condition-এ WHERE ব্যবহার | Aggregate Group Filter করতে HAVING ব্যবহার করতে হবে |
| GROUP BY ছাড়া সাধারণ Column SELECT করা | Non-Aggregated Column-গুলো GROUP BY-তে রাখতে হবে |
| Foreign Key সবসময় Unique মনে করা | One-to-Many-তে FK Duplicate হতে পারে |
| Foreign Key নিজে NULL আটকায় মনে করা | দরকার হলে `NOT NULL` দিতে হবে |
| সব জায়গায় `ON DELETE CASCADE` ব্যবহার | Data Loss-এর প্রভাব বুঝে Action বেছে নিতে হবে |
| PostgreSQL Child FK Column-এ Index বানায় মনে করা | প্রয়োজন অনুযায়ী Index নিজে তৈরি করতে হয় |

---

# 9. দ্রুত Revision Cheat Sheet

| Topic | Syntax / উদাহরণ | কাজ |
|---|---|---|
| NULL পরীক্ষা | `WHERE phone IS NULL` | NULL খোঁজা |
| COALESCE | `COALESCE(phone, 'Unknown')` | প্রথম Non-NULL Value |
| LIMIT | `LIMIT 10` | সর্বোচ্চ ১০টি Row |
| OFFSET | `OFFSET 20` | প্রথম ২০টি Row বাদ |
| Pagination | `(page - 1) * limit` | Offset হিসাব |
| UPDATE | `UPDATE t SET x = 1 WHERE id = 1` | Data পরিবর্তন |
| RETURNING | `UPDATE ... RETURNING *` | পরিবর্তিত Row দেখা |
| DELETE | `DELETE FROM t WHERE id = 1` | নির্দিষ্ট Row মুছা |
| TRUNCATE | `TRUNCATE TABLE t` | সব Row সরানো |
| DROP | `DROP TABLE t` | Table সরানো |
| COUNT | `COUNT(*)` | Row গণনা |
| SUM | `SUM(amount)` | যোগফল |
| AVG | `AVG(price)` | গড় |
| GROUP BY | `GROUP BY department` | একই Value-এর Row Group |
| HAVING | `HAVING COUNT(*) > 2` | Group Filter |
| Foreign Key | `REFERENCES parent(id)` | অন্য Table Reference |
| CASCADE | `ON DELETE CASCADE` | Parent Delete হলে Child Delete |
| SET NULL | `ON DELETE SET NULL` | Child FK NULL |
| Junction Table | দুটি FK + Composite PK | Many-to-Many Relationship |

---

# 10. Practice Assignment

নিজে SQL লিখে নিচের Task-গুলো সমাধান করো। আগে Query লেখার চেষ্টা করবে, তারপর Result `SELECT` দিয়ে যাচাই করবে।

## Part A — COALESCE এবং NULL

1. `students` Table থেকে `name` ও `phone` দেখাও। Phone NULL হলে `Not Provided` দেখাও।
2. Marks NULL হলে Result-এ 0 দেখাও; Database-এর মূল Value পরিবর্তন করবে না।
3. `products` Table-এ Discount NULL হলে 0 ধরে Final Price বের করো।
4. `orders` Table-এ নির্দিষ্ট Customer-এর কোনো Order না থাকলে Total Sales 0 দেখাও।

## Part B — LIMIT এবং Pagination

5. প্রথম ৫ জন Student দেখাও।
6. সবচেয়ে বেশি Marks পাওয়া ৩ জন Student দেখাও; সমান Marks হলে ID দিয়ে স্থিতিশীল Ordering দাও।
7. প্রতি Page-এ ৫ জন করে Page 2-এর Query লেখো।
8. Page 4 এবং Limit 10 হলে OFFSET কত হবে, তা হিসাব করে Query লেখো।
9. `CSE` Department-এর Student-দের ID অনুযায়ী সাজিয়ে প্রতি Page-এ ৩ জন করে Page 2 দেখাও।

## Part C — UPDATE

10. ID 1-এর Student-এর Age পরিবর্তন করো।
11. ID 2-এর Name, Email এবং Department এক Query-তে Update করো।
12. CSE Department-এর Student-দের Marks 5 বাড়াও।
13. Marks NULL এমন Student-দের Marks 0 করো।
14. Marks অনুযায়ী `CASE` ব্যবহার করে Grade Update করো।
15. `RETURNING` ব্যবহার করে Update হওয়া Row দেখাও।
16. Transaction শুরু করে একটি Update করো; প্রথমবার `ROLLBACK`, পরে আবার Update করে `COMMIT` অনুশীলন করো।

## Part D — DELETE

17. ID 3-এর Student Delete করো।
18. যেসব Student-এর Department BBA, তাদের Delete করার আগে SELECT দিয়ে যাচাই করো। তারপর Delete করো।
19. `RETURNING` ব্যবহার করে Delete হওয়া Row দেখাও।
20. Transaction-এর মধ্যে Delete করে `ROLLBACK` করে Data ফিরে এসেছে কি না যাচাই করো।
21. Test Table তৈরি করে `TRUNCATE` অনুশীলন করো। Table Structure আছে কি না যাচাই করো।
22. আলাদা Test Table তৈরি করে `DROP TABLE` অনুশীলন করো।
23. Soft Delete-এর জন্য `is_deleted` ও `deleted_at` Column তৈরি করে Delete এবং Restore অনুশীলন করো।

## Part E — GROUP BY

24. Department অনুযায়ী Student সংখ্যা বের করো।
25. Department অনুযায়ী মোট, গড়, সর্বোচ্চ এবং সর্বনিম্ন Marks বের করো।
26. Department এবং Gender অনুযায়ী Student সংখ্যা বের করো।
27. শুধু বয়স ২০ বা বেশি এমন Student নিয়ে Department অনুযায়ী Group করো।
28. যেসব Department-এ কমপক্ষে ৩ জন Student আছে, সেগুলো `HAVING` দিয়ে দেখাও।
29. Customer অনুযায়ী মোট Order সংখ্যা ও Total Spending বের করো।
30. এমন Customer-দেরও দেখাও যাদের কোনো Order নেই; তাদের Count এবং Spending 0 দেখাও।

## Part F — Foreign Key

31. `departments` Parent Table তৈরি করো।
32. `students` Child Table তৈরি করে `department_id`-কে Foreign Key বানাও।
33. Valid Department ID দিয়ে Student Insert করো।
34. Invalid Department ID দিয়ে Insert করে Foreign Key Error বোঝো।
35. `students` এবং `departments` JOIN করে Student ও Department Name দেখাও।
36. আলাদা Test Table-এ `ON DELETE CASCADE` পরীক্ষা করো।
37. `ON DELETE SET NULL` পরীক্ষা করো।
38. `ON DELETE RESTRICT` পরীক্ষা করো।
39. `student_profiles` Table দিয়ে One-to-One Relationship তৈরি করো।
40. `courses` এবং `enrollments` দিয়ে Many-to-Many Relationship তৈরি করো।

---

## শেখার সঠিক পদ্ধতি

1. প্রতিটি Topic-এর Syntax শুধু মুখস্থ না করে Sample Table-এ নিজে চালাও।
2. Query চালানোর আগে অনুমান করো Result কেমন হবে।
3. তারপর Query চালিয়ে Actual Result-এর সঙ্গে তুলনা করো।
4. `UPDATE` এবং `DELETE` অনুশীলনের সময় Test Database ব্যবহার করো।
5. Foreign Key শেখার সময় Parent ও Child Table হাতে এঁকে Relationship বুঝে নাও।
6. GROUP BY অনুশীলনের সময় `WHERE`, `HAVING`, `JOIN` এবং Aggregate Function একসঙ্গে ব্যবহার করো।

**এই নোটের মূল লক্ষ্য:** শুধু SQL Query লেখা নয়; বরং Data কীভাবে সংরক্ষিত, সম্পর্কিত, বিশ্লেষিত, পরিবর্তিত এবং নিরাপদে পরিচালিত হয়—সেই Database Engineering Mindset তৈরি করা।

---

**Happy Learning! Keep Practicing PostgreSQL.**
>>>>>>> bec1d25 (readme.md file for new postgresql command)
