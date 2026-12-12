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
