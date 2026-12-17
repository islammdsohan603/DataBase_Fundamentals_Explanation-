# PostgreSQL End-to-End Practical Assignment

## University Course Management System — Database Engineering to SaaS Foundation

> **আগের Assignment-এর ধারাবাহিকতা:** PostgreSQL Practical Assignment — INNER JOIN & Relational Queries  
> **Level:** Beginner → Intermediate → Advanced → SaaS Foundation  
> **ভাষা:** বাংলা  
> **Project Type:** University Management & Course Enrollment System  
> **মূল লক্ষ্য:** PostgreSQL-এর এখন পর্যন্ত শেখা বিষয়গুলো একটি সম্পর্কিত বাস্তব Database Project-এ প্রয়োগ করা; শুধু Query লেখা নয়, Data Integrity, Transaction Safety, Audit Logging এবং Query Performance বোঝা।

---

## সূচিপত্র

1. [Assignment-এর উদ্দেশ্য](#1-assignment-এর-উদ্দেশ্য)
2. [এখন পর্যন্ত শেখা Topic Coverage](#2-এখন-পর্যন্ত-শেখা-topic-coverage)
3. [Project Scenario ও Business Rules](#3-project-scenario-ও-business-rules)
4. [Database Relationship ও Data Model](#4-database-relationship-ও-data-model)
5. [Database Setup](#5-database-setup)
6. [Sample Data Insert](#6-sample-data-insert)
7. [Data Integrity যাচাই](#7-data-integrity-যাচাই)
8. [Level 1 — SELECT, Filtering ও Sorting](#8-level-1--select-filtering-ও-sorting)
9. [Level 2 — INSERT, UPDATE, DELETE ও ALTER TABLE](#9-level-2--insert-update-delete-ও-alter-table)
10. [Level 3 — JOIN ও Relational Queries](#10-level-3--join-ও-relational-queries)
11. [Level 4 — Aggregate, GROUP BY ও HAVING](#11-level-4--aggregate-group-by-ও-having)
12. [Level 5 — NULL, COALESCE ও CASE](#12-level-5--null-coalesce-ও-case)
13. [Level 6 — Subquery ও EXISTS](#13-level-6--subquery-ও-exists)
14. [Level 7 — SQL/PLpgSQL Functions](#14-level-7--sqlplpgsql-functions)
15. [Level 8 — Views](#15-level-8--views)
16. [Level 9 — Triggers ও Audit Logging](#16-level-9--triggers-ও-audit-logging)
17. [Level 10 — Transactions ও Concurrency](#17-level-10--transactions-ও-concurrency)
18. [Level 11 — Indexing ও Query Performance](#18-level-11--indexing-ও-query-performance)
19. [Level 12 — Integrated Backend Tasks](#19-level-12--integrated-backend-tasks)
20. [Debugging Challenges](#20-debugging-challenges)
21. [Final Project Challenge](#21-final-project-challenge)
22. [Optional SaaS Multi-Tenant Challenge](#22-optional-saas-multi-tenant-challenge)
23. [GitHub Submission Structure](#23-github-submission-structure)
24. [Assessment Checklist ও Rubric](#24-assessment-checklist-ও-rubric)
25. [নিজের Progress Track করো](#25-নিজের-progress-track-করো)

---

# 1. Assignment-এর উদ্দেশ্য

তুমি একটি University Course Management System-এর Database Developer। University-তে একাধিক Department, Student, Instructor এবং Course রয়েছে। Students বিভিন্ন Course-এ Enroll করে, Result পায়, প্রয়োজনে Enrollment Cancel করে। Management Team বিভিন্ন Report দেখতে চায়। Admin-কে জানতে হয় কখন কোন Enrollment পরিবর্তন বা Delete হয়েছে। একই সময়ে একাধিক Student Enroll করার চেষ্টা করলেও কোনো Course-এর Capacity অতিক্রম করা যাবে না।

এই Assignment-এ তুমি একই Database নিয়ে ধাপে ধাপে কাজ করবে। প্রথমে Table ও Relationship বুঝবে, তারপর Query লিখবে, এরপর Function, Trigger, Transaction এবং Index ব্যবহার করবে। সবশেষে Backend API থেকে নিরাপদভাবে Database Operation করার অনুশীলন করবে।

এই Assignment শেষ করলে তুমি যেন:

- Primary Key, Foreign Key, One-to-Many ও Many-to-Many Relationship ব্যাখ্যা করতে পারো।
- Constraint ব্যবহার করে ভুল বা অসম্ভব Data আটকাতে পারো।
- SELECT, WHERE, AND, OR, NOT, BETWEEN, IN, LIKE ও ILIKE ব্যবহার করতে পারো।
- INSERT, UPDATE, DELETE এবং ALTER TABLE করতে পারো।
- INNER, LEFT, RIGHT ও FULL JOIN-এর ব্যবহার বুঝতে পারো।
- GROUP BY, HAVING এবং Aggregate Functions দিয়ে Report তৈরি করতে পারো।
- NULL, COALESCE ও CASE ব্যবহার করতে পারো।
- WHERE, FROM, SELECT, HAVING, IN, EXISTS এবং Correlated Subquery লিখতে পারো।
- SQL ও PL/pgSQL Function তৈরি এবং Call করতে পারো।
- Trigger দিয়ে Audit Log তৈরি করতে পারো।
- BEGIN, COMMIT, ROLLBACK ও SAVEPOINT ব্যবহার করতে পারো।
- Concurrent Enrollment-এর সময় Race Condition এবং Overbooking প্রতিরোধ করতে পারো।
- B-tree, Composite, Partial, Expression ও Unique Index-এর ব্যবহার বুঝতে পারো।
- EXPLAIN ANALYZE দিয়ে Query Plan পরীক্ষা করতে পারো।
- Node.js/TypeScript Backend-এ একই Connection দিয়ে Transaction চালাতে পারো।

**Assignment-এর নিয়ম:** প্রতিটি Task নিজে সমাধান করবে। Query লিখে থেমে যাবে না—কেন ওই JOIN, Constraint, Function বা Index ব্যবহার করেছ, সেটিও নিজের ভাষায় ব্যাখ্যা করবে।

# 2. এখন পর্যন্ত শেখা Topic Coverage

| শেখা বিষয় | এই Assignment-এ প্রয়োগ |
|---|---|
| Database, Table, Row, Column | Database Schema ও Table Design |
| Primary Key, Foreign Key | প্রতিটি Entity ও Relationship |
| One-to-Many, Many-to-Many | Department, Student, Course, Enrollment |
| Normalization ও Junction Table | `enrollments` Table |
| Data Types | `INT`, `VARCHAR`, `NUMERIC`, `DATE`, `TIMESTAMPTZ`, `JSONB`, `BOOLEAN` |
| Constraints | `NOT NULL`, `UNIQUE`, `CHECK`, `DEFAULT`, PK, FK |
| CREATE / ALTER TABLE | Schema তৈরি ও পরিবর্তন |
| INSERT / UPDATE / DELETE | Data Management |
| SELECT ও Alias | Data Retrieval |
| Comparison Operators | `=`, `<>`, `>`, `<`, `>=`, `<=` |
| BETWEEN / IN / NOT IN | Range ও Set Filtering |
| AND / OR / NOT | একাধিক Condition |
| LIKE / ILIKE | Pattern Matching |
| ORDER BY / LIMIT / OFFSET | Sorting ও Pagination |
| NULL / COALESCE | Missing Data Handle করা |
| INNER / LEFT / RIGHT / FULL JOIN | Relational Query |
| COUNT / SUM / AVG / MIN / MAX | Summary ও Calculation |
| GROUP BY / HAVING | Group Report ও Filtering |
| Subquery | Scalar, IN, EXISTS, FROM, HAVING, Correlated |
| CASE | Conditional Output |
| SQL Function | Reusable SQL Logic |
| PL/pgSQL Function | BEGIN, END, IF, RETURN |
| Trigger | Automatic Database Action |
| OLD / NEW / TG_OP | Update ও Delete Audit |
| View | Reusable Reporting Query |
| Transaction / ACID | Atomic Enrollment ও Cancellation |
| SAVEPOINT | Partial Rollback |
| Isolation / FOR UPDATE | Concurrent Request ও Row Locking |
| Indexing | Search ও Join Performance |
| EXPLAIN ANALYZE | Query Execution Plan |

---

# 3. Project Scenario ও Business Rules

তুমি একটি University Course Management System-এর Database তৈরি করবে। এই System-এ:

1. একটি University-তে একাধিক Department থাকবে।
2. একটি Department-এর অধীনে অনেক Student ও Instructor থাকতে পারবে।
3. একটি Department একাধিক Course পরিচালনা করবে।
4. একজন Instructor একাধিক Course পড়াতে পারবেন; কোনো Course-এর Instructor পরে Assign করা হতে পারে।
5. একজন Student একাধিক Course-এ Enroll করতে পারবে এবং একটি Course-এ একাধিক Student থাকতে পারবে।
6. প্রতিটি Course-এর নির্দিষ্ট Capacity থাকবে। Capacity পূর্ণ হলে নতুন Enrollment গ্রহণ করা যাবে না।
7. Course-এ একটি Available Seat Counter থাকবে, যা Enrollment ও Cancellation-এর সঙ্গে Transaction-এর মধ্যে Update করতে হবে।
8. একই Student একই Course-এ একাধিকবার Active Enrollment করতে পারবে না। এই Assignment-এর Schema-তে একই Student-Course Pair একবারই রাখা হবে।
9. Enrollment-এর Score এখনো প্রকাশিত না হলে সেটি NULL থাকবে।
10. Enrollment-এর Status পরিবর্তন বা Enrollment Delete হলে Audit Log তৈরি হবে।
11. সব Seat Update ও Enrollment Insert/Cancel Operation নিরাপদ Transaction-এর মধ্যে করতে হবে।

> **Scope Note:** এটি একটি শেখার Project এবং SaaS-এ যাওয়ার ভিত্তি। এটি এখনো পূর্ণ Multi-Tenant SaaS Schema নয়। Multi-Tenant Design-এর জন্য শেষে Optional Challenge আছে।

# 4. Database Relationship ও Data Model

এই Project-এ পাঁচটি মূল Table এবং একটি Audit Table থাকবে:

1. `departments` — Department-এর তথ্য।
2. `students` — Student-এর তথ্য।
3. `instructors` — Instructor-এর তথ্য।
4. `courses` — Course, Capacity ও Available Seat-এর তথ্য।
5. `enrollments` — Student কোন Course-এ Enroll করেছে।
6. `enrollment_audit_logs` — Enrollment Update/Delete History।

## 4.1 ER Diagram

```mermaid
erDiagram
    DEPARTMENTS ||--o{ STUDENTS : has
    DEPARTMENTS ||--o{ INSTRUCTORS : has
    DEPARTMENTS ||--o{ COURSES : offers
    INSTRUCTORS o|--o{ COURSES : teaches
    STUDENTS ||--o{ ENROLLMENTS : makes
    COURSES ||--o{ ENROLLMENTS : receives
    ENROLLMENTS ||--o{ ENROLLMENT_AUDIT_LOGS : records

    DEPARTMENTS {
        int id PK
        varchar department_name UK
    }
    STUDENTS {
        int id PK
        varchar full_name
        varchar email UK
        smallint age
        int department_id FK
        boolean is_active
        date registered_at
    }
    INSTRUCTORS {
        int id PK
        varchar full_name
        varchar email UK
        int department_id FK
        boolean is_active
    }
    COURSES {
        int id PK
        varchar course_code UK
        varchar title
        int department_id FK
        int instructor_id FK
        int capacity
        int available_seats
        boolean is_active
    }
    ENROLLMENTS {
        int id PK
        int student_id FK
        int course_id FK
        timestamptz enrolled_at
        varchar status
        numeric score
    }
    ENROLLMENT_AUDIT_LOGS {
        bigint id PK
        int enrollment_id
        varchar operation_type
        jsonb old_data
        jsonb new_data
        timestamptz changed_at
    }
```

## 4.2 Relationship ব্যাখ্যা

- Department → Students: One-to-Many.
- Department → Instructors: One-to-Many.
- Department → Courses: One-to-Many.
- Instructor → Courses: One-to-Many; `instructor_id` NULL হতে পারে।
- Students ↔ Courses: Many-to-Many; `enrollments` Junction Table-এর মাধ্যমে।
- Enrollment → Audit Logs: একটি Enrollment-এর একাধিক Audit Record হতে পারে।

## 4.3 গুরুত্বপূর্ণ Design Decision

- `enrollments.id` আলাদা Primary Key রাখা হয়েছে, যাতে Audit Log ও Backend API-তে Enrollment-কে সহজে শনাক্ত করা যায়।
- `(student_id, course_id)`-এর ওপর UNIQUE Constraint আছে, যাতে Duplicate Enrollment না হয়।
- `available_seats` এবং `capacity` আলাদা রাখা হয়েছে। `available_seats` কখনো Negative বা Capacity-এর বেশি হতে পারবে না।
- `enrollment_audit_logs`-এ Enrollment-এর ID-কে Foreign Key করা হয়নি। কারণ মূল Enrollment Delete হলেও Audit History রাখতে হবে।
- Course-এর Available Seat Counter এবং Enrollment Table একসঙ্গে Transaction-এর মধ্যে Update করতে হবে। একটি পরিবর্তন ব্যর্থ হলে অন্যটিও Rollback করতে হবে।

---

# 5. Database Setup

প্রথমে নতুন Database তৈরি করো:

```sql
CREATE DATABASE university_saas_practice;
```

তারপর Beekeeper Studio / pgAdmin / psql থেকে ওই Database-এ Connect করো। পরের সব SQL ওই Database-এ Execute করবে।

> **সতর্কতা:** Setup Script নতুন বা খালি Database-এর জন্য। আগে থেকে একই নামে Table থাকলে Test Database ব্যবহার করো। Production Database-এ অজানা অবস্থায় `DROP TABLE` চালাবে না।

## 5.1 Departments

```sql
CREATE TABLE departments (
    id SERIAL PRIMARY KEY,
    department_name VARCHAR(100) NOT NULL UNIQUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

## 5.2 Students

```sql
CREATE TABLE students (
    id SERIAL PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    age SMALLINT CHECK (age BETWEEN 16 AND 80),
    department_id INT NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    registered_at DATE NOT NULL DEFAULT CURRENT_DATE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT fk_students_department
        FOREIGN KEY (department_id)
        REFERENCES departments(id)
        ON DELETE RESTRICT
);
```

## 5.3 Instructors

```sql
CREATE TABLE instructors (
    id SERIAL PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    department_id INT NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT fk_instructors_department
        FOREIGN KEY (department_id)
        REFERENCES departments(id)
        ON DELETE RESTRICT
);
```

## 5.4 Courses

```sql
CREATE TABLE courses (
    id SERIAL PRIMARY KEY,
    course_code VARCHAR(20) NOT NULL UNIQUE,
    title VARCHAR(150) NOT NULL,
    credits SMALLINT NOT NULL CHECK (credits BETWEEN 1 AND 6),
    department_id INT NOT NULL,
    instructor_id INT,
    capacity INT NOT NULL CHECK (capacity > 0),
    available_seats INT NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT fk_courses_department
        FOREIGN KEY (department_id)
        REFERENCES departments(id)
        ON DELETE RESTRICT,

    CONSTRAINT fk_courses_instructor
        FOREIGN KEY (instructor_id)
        REFERENCES instructors(id)
        ON DELETE SET NULL,

    CONSTRAINT check_available_seats
        CHECK (available_seats >= 0 AND available_seats <= capacity)
);
```

## 5.5 Enrollments — Junction / Transaction Table

```sql
CREATE TABLE enrollments (
    id SERIAL PRIMARY KEY,
    student_id INT NOT NULL,
    course_id INT NOT NULL,
    enrolled_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    status VARCHAR(20) NOT NULL DEFAULT 'enrolled'
        CHECK (status IN ('enrolled', 'completed', 'dropped', 'cancelled')),
    score NUMERIC(5, 2) CHECK (score BETWEEN 0 AND 100),

    CONSTRAINT fk_enrollments_student
        FOREIGN KEY (student_id)
        REFERENCES students(id)
        ON DELETE RESTRICT,

    CONSTRAINT fk_enrollments_course
        FOREIGN KEY (course_id)
        REFERENCES courses(id)
        ON DELETE RESTRICT,

    CONSTRAINT uq_student_course UNIQUE (student_id, course_id)
);
```

## 5.6 Enrollment Audit Logs

```sql
CREATE TABLE enrollment_audit_logs (
    id BIGSERIAL PRIMARY KEY,
    enrollment_id INT NOT NULL,
    student_id INT,
    course_id INT,
    operation_type VARCHAR(10) NOT NULL
        CHECK (operation_type IN ('UPDATE', 'DELETE')),
    old_data JSONB,
    new_data JSONB,
    db_user TEXT NOT NULL DEFAULT CURRENT_USER,
    changed_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

`old_data` ও `new_data` JSONB-তে সম্পূর্ণ Enrollment Row রাখা যাবে। DELETE হলে `new_data` NULL থাকবে।

---

# 6. Sample Data Insert

নিচের Insert Order অনুসরণ করবে, কারণ Foreign Key-এর Parent Table আগে Insert করতে হয়। নতুন Database-এ ID-গুলো এই ক্রমে তৈরি হবে।

## 6.1 Departments

```sql
INSERT INTO departments (department_name)
VALUES
    ('CSE'),
    ('EEE'),
    ('BBA'),
    ('English'),
    ('Architecture');
```

## 6.2 Students

```sql
INSERT INTO students (full_name, email, age, department_id)
VALUES
    ('Rahim Ahmed', 'rahim@example.com', 22, 1),
    ('Karim Hasan', 'karim@example.com', 23, 2),
    ('Sakib Khan', 'sakib@example.com', 21, 1),
    ('Nadia Islam', 'nadia@example.com', 24, 3),
    ('Hasan Mahmud', 'hasan@example.com', 22, 1),
    ('Imran Hossain', 'imran@example.com', 21, 2),
    ('Tania Akter', 'tania@example.com', 20, 4),
    ('Rafi Ahmed', 'rafi@example.com', 25, 3),
    ('Mim Akter', 'mim@example.com', 19, 1);
```

## 6.3 Instructors

```sql
INSERT INTO instructors (full_name, email, department_id)
VALUES
    ('Dr. Anisur Rahman', 'anis@example.com', 1),
    ('Farzana Rahman', 'farzana@example.com', 1),
    ('Mahmud Hasan', 'mahmud@example.com', 2),
    ('Nusrat Jahan', 'nusrat@example.com', 3),
    ('Kamal Uddin', 'kamal@example.com', 4);
```

## 6.4 Courses

`available_seats` শুরুতেই Capacity-এর সমান থাকবে। Enrollment Insert করার পর সেটি নিচের মতো কমানো থাকবে—তাই Seed Data-তে বর্তমান Available Seats দেওয়া হয়েছে।

```sql
INSERT INTO courses (
    course_code, title, credits, department_id,
    instructor_id, capacity, available_seats
)
VALUES
    ('CSE101', 'Introduction to Programming', 3, 1, 1, 30, 27),
    ('CSE201', 'Data Structures', 4, 1, 2, 30, 28),
    ('CSE301', 'Database Systems', 3, 1, 1, 25, 23),
    ('EEE101', 'Circuit Analysis', 3, 2, 3, 30, 28),
    ('BBA101', 'Principles of Management', 3, 3, 4, 30, 28),
    ('ENG101', 'Academic English', 2, 4, NULL, 20, 19),
    ('CSE401', 'Operating Systems', 4, 1, NULL, 20, 20);
```

## 6.5 Enrollments

```sql
INSERT INTO enrollments (
    student_id, course_id, enrolled_at, status, score
)
VALUES
    (1, 1, '2026-01-10 10:00:00+06', 'completed', 88),
    (1, 2, '2026-01-12 10:00:00+06', 'completed', 79),
    (1, 3, '2026-02-01 10:00:00+06', 'enrolled', NULL),
    (2, 4, '2026-01-15 10:00:00+06', 'completed', 81),
    (3, 1, '2026-01-11 10:00:00+06', 'completed', 75),
    (3, 2, '2026-01-13 10:00:00+06', 'completed', 84),
    (4, 5, '2026-01-20 10:00:00+06', 'completed', 90),
    (5, 1, '2026-01-14 10:00:00+06', 'completed', 68),
    (5, 3, '2026-02-02 10:00:00+06', 'completed', 73),
    (6, 4, '2026-01-16 10:00:00+06', 'completed', 87),
    (7, 6, '2026-02-05 10:00:00+06', 'enrolled', NULL),
    (8, 5, '2026-01-21 10:00:00+06', 'completed', 77);
```

### Sample Data-তে ইচ্ছাকৃতভাবে রাখা Edge Cases

- Mim Akter কোনো Course-এ Enroll করেনি।
- CSE401-এ কোনো Student Enroll করেনি।
- Architecture Department-এ কোনো Student, Instructor বা Course নেই।
- Kamal Uddin কোনো Course পড়াচ্ছেন না।
- ENG101 ও CSE401-এর Instructor NULL।
- কিছু Enrollment-এর Score NULL।
- কিছু Course-এ একাধিক Student আছে।

## 6.6 Data Count যাচাই

```sql
SELECT 'departments' AS table_name, COUNT(*) FROM departments
UNION ALL
SELECT 'students', COUNT(*) FROM students
UNION ALL
SELECT 'instructors', COUNT(*) FROM instructors
UNION ALL
SELECT 'courses', COUNT(*) FROM courses
UNION ALL
SELECT 'enrollments', COUNT(*) FROM enrollments;
```

Expected Count:

| Table | Rows |
|---|---:|
| departments | 5 |
| students | 9 |
| instructors | 5 |
| courses | 7 |
| enrollments | 12 |

---

# 7. Data Integrity যাচাই

প্রথমে নিশ্চিত হবে Data-গুলো Business Rules মানছে।

## Task 1: সব Table-এর Data পরীক্ষা

প্রতিটি Table-এর Data `ORDER BY` করে দেখাও।

## Task 2: Duplicate Email আটকানো

একই Email দিয়ে দ্বিতীয় Student Insert করার চেষ্টা করো। কোন Constraint Error দেয় এবং কেন?

## Task 3: Invalid Age আটকানো

Age 10 এবং 100 দিয়ে Student Insert করার চেষ্টা করো। `CHECK` Constraint কীভাবে কাজ করে ব্যাখ্যা করো।

## Task 4: Invalid Score আটকানো

Score 105 দিয়ে Enrollment Insert/Update করার চেষ্টা করো।

## Task 5: Invalid Available Seats আটকানো

একটি Course-এর `available_seats = -1` করার চেষ্টা করো। Database কেন Reject করে?

## Task 6: Foreign Key Protection

অস্তিত্ব নেই এমন `department_id` দিয়ে Student Insert করার চেষ্টা করো। Foreign Key কীভাবে Data Integrity রক্ষা করে?

## Task 7: ON DELETE আচরণ

- Student-এর সঙ্গে Enrollment থাকলে Student Delete করার চেষ্টা করো।
- Instructor Delete করলে Course-এর `instructor_id` কী হয়?
- দুইটি আচরণের পার্থক্য ব্যাখ্যা করো (`RESTRICT` বনাম `SET NULL`)।

---

# 8. Level 1 — SELECT, Filtering ও Sorting

**লক্ষ্য:** একটি Table থেকে প্রয়োজনীয় Data বের করা এবং বিভিন্ন Condition প্রয়োগ করা।

## Task 8: Basic SELECT

- সব Student-এর Name ও Email দেখাও।
- শুধু Active Student দেখাও।
- শুধু `full_name`, `age`, `registered_at` দেখাও।

## Task 9: Comparison Operators

- Age 20-এর বেশি Student।
- Age 22 বা তার বেশি Student।
- Age 25-এর কম Student।
- Active নয় এমন Student।

## Task 10: BETWEEN / NOT BETWEEN

- Age 20 থেকে 23-এর মধ্যে Student।
- Age 20 থেকে 23-এর বাইরে Student।

## Task 11: IN / NOT IN

- Department ID 1, 2 ও 3-এর Student।
- Department ID 1 ও 2 ছাড়া অন্য Department-এর Student।

## Task 12: AND / OR / NOT

- Active এবং Age 20-এর বেশি Student।
- Age 20-এর কম অথবা 24-এর বেশি Student।
- যেসব Student Active নয়, তাদের বের করো।

## Task 13: LIKE / ILIKE

নিচের Pattern অনুযায়ী Student Name ও Email খুঁজে বের করো:

- Name `R` দিয়ে শুরু।
- Name `n` দিয়ে শেষ।
- Email-এ `example` আছে।
- Case-insensitive ভাবে Name `m` দিয়ে শুরু।

## Task 14: NULL Handling

- যেসব Course-এর Instructor নেই, সেগুলো বের করো।
- যেসব Enrollment-এর Score NULL, সেগুলো বের করো।
- `IS NULL` এবং `= NULL`-এর পার্থক্য ব্যাখ্যা করো।

## Task 15: ORDER BY / LIMIT / OFFSET

- বয়স অনুযায়ী Student-দের Descending Order-এ দেখাও।
- প্রথম ৩ জন Student দেখাও।
- প্রতি Page-এ ৩ জন করে Student দেখিয়ে Page 1, 2 ও 3 তৈরি করো।
- Pagination Query-তে Unique Sort Key কেন দরকার ব্যাখ্যা করো।

---

# 9. Level 2 — INSERT, UPDATE, DELETE ও ALTER TABLE

**লক্ষ্য:** CRUD এবং Schema Change নিরাপদভাবে অনুশীলন করা।

## Task 16: INSERT

- নতুন Department তৈরি করো।
- নতুন Student তৈরি করো।
- নতুন Course তৈরি করো।
- `RETURNING *` দিয়ে Insert হওয়া Row দেখাও।

## Task 17: UPDATE

- নির্দিষ্ট Student-এর Email পরিবর্তন করো।
- একটি Course-এর Instructor Assign করো।
- একটি Student-কে Inactive করো।
- `WHERE` ছাড়া UPDATE চালালে কী ঝুঁকি, তা ব্যাখ্যা করো।

## Task 18: DELETE

- এমন একটি Test Student Delete করো যার কোনো Enrollment নেই।
- Enrollment থাকা Student Delete করার চেষ্টা করো; Constraint কীভাবে বাধা দেয়?
- DELETE করার আগে SELECT দিয়ে Target Row যাচাই করার অভ্যাস তৈরি করো।

## Task 19: ALTER TABLE

- `students`-এ `phone VARCHAR(20)` Column যোগ করো।
- `phone`-এর Default বা Constraint প্রয়োজন কি না যুক্তি দাও।
- Column Rename করো।
- একটি Test Column যোগ করে পরে Drop করো।
- `courses`-এ `description TEXT` Column যোগ করো।

## Task 20: Transaction ছাড়া ভুল Update-এর ঝুঁকি

একটি Test Row-এর Data Update করো। ভুল বুঝতে পারলে সাধারণভাবে কীভাবে ঠিক করবে? এরপর একই কাজ Transaction দিয়ে করে ROLLBACK-এর সুবিধা দেখাও।

---

# 10. Level 3 — JOIN ও Relational Queries

**লক্ষ্য:** Relationship ব্যবহার করে একাধিক Table থেকে Data বের করা।

## Task 21: Student ও Department

Student Name, Email এবং Department Name দেখাও।

## Task 22: Course ও Department

Course Code, Title, Credits এবং Department Name দেখাও।

## Task 23: Course ও Instructor

Course Title এবং Instructor Name দেখাও। NULL Instructor-সহ সব Course দেখাতে কোন JOIN লাগবে?

## Task 24: Student, Enrollment ও Course

Student Name, Course Title, Enrollment Date, Status ও Score দেখাও।

## Task 25: চারটি Table JOIN

Student, Enrollment, Course এবং Instructor এক Query-তে যুক্ত করে পূর্ণ Enrollment Report তৈরি করো। Instructor NULL হলে Row যেন বাদ না যায়।

## Task 26: LEFT JOIN — Enrollment নেই এমন Student-সহ

সব Student দেখাও, Enrollment না থাকলেও। Enrollment না থাকলে Course ID NULL হবে।

## Task 27: RIGHT JOIN

সব Department দেখিয়ে তাদের Student তথ্য আনো। একই Result LEFT JOIN দিয়ে লিখে তুলনা করো। কোন Table-কে বাম পাশে রাখলে Query পড়তে সহজ হয়?

## Task 28: FULL JOIN

Student ও Department-এর মধ্যে Matching এবং Unmatched Row দেখানোর একটি Query লেখো। এই Schema-তে Department FK বাধ্যতামূলক হওয়ায় কোন ধরনের Unmatched Row বাস্তবে সম্ভব, তা ব্যাখ্যা করো।

## Task 29: Duplicate Row বোঝা

Student ও Enrollment JOIN করে Student Name দেখাও। এরপর DISTINCT যোগ করো। একই Student একাধিকবার কেন আসতে পারে?

## Task 30: JOIN + Filter + Pagination

CSE Department-এর Student-দের বয়স Descending Order-এ সাজিয়ে প্রতি Page-এ ২ জন দেখাও।

---

# 11. Level 4 — Aggregate, GROUP BY ও HAVING

**লক্ষ্য:** Management Report তৈরি করা।

## Task 31: Department-wise Student Count

প্রতিটি Department-এ কতজন Student আছে বের করো। কোনো Student না থাকা Department-ও দেখাবে।

## Task 32: Course-wise Enrollment Count

প্রতিটি Course-এ কতটি Enrollment Record আছে বের করো। কোনো Enrollment না থাকা Course-ও দেখাবে।

## Task 33: Course-wise Average Score

প্রতিটি Course-এর Average Published Score দুই Decimal Place-এ দেখাও। NULL Score যেন Average-এ গণনা না হয়।

## Task 34: Highest, Lowest ও Average Score

প্রতিটি Course-এর `MAX`, `MIN`, `AVG` Score বের করো।

## Task 35: Department-wise Course Count ও Total Credits

প্রতিটি Department কতটি Course পরিচালনা করছে এবং মোট Credits কত, তা বের করো।

## Task 36: HAVING

যেসব Course-এ অন্তত ২টি Enrollment আছে, সেগুলো দেখাও।

## Task 37: Average Score Filter

যেসব Course-এর Average Published Score 80-এর বেশি, সেগুলো দেখাও।

## Task 38: COUNT(*) বনাম COUNT(column)

LEFT JOIN দিয়ে Department-wise Student Count বের করো। `COUNT(*)` এবং `COUNT(s.id)` ব্যবহার করে পার্থক্য দেখাও। Architecture-এর মতো Empty Department-এ কী Result আসে?

## Task 39: Row Multiplication

Departments-এর সঙ্গে Students ও Courses সরাসরি JOIN করে দুই ধরনের Count বের করার চেষ্টা করো। Count কেন বেড়ে যেতে পারে? আলাদা Subquery-তে Summary বানিয়ে সমাধান করো। CTE এখনো শেখা না থাকলে সেটি পরে আলাদা Topic হিসেবে শিখতে পারো।

---

# 12. Level 5 — NULL, COALESCE ও CASE

## Task 40: COALESCE দিয়ে Default Value

- Instructor NULL হলে `Not Assigned` দেখাও।
- Course Enrollment Count NULL/শূন্য হলে 0 দেখাও।
- Score NULL হলে `Pending` দেখাও।

## Task 41: CASE দিয়ে Result Grade

Score অনুযায়ী Label তৈরি করো:

| Score | Label |
|---|---|
| 80–100 | A |
| 70–79.99 | B |
| 60–69.99 | C |
| 50–59.99 | D |
| 0–49.99 | F |
| NULL | Pending |

`CASE WHEN` ব্যবহার করবে।

## Task 42: CASE দিয়ে Enrollment Status Summary

একটি Report-এ `enrolled`, `completed`, `dropped`, `cancelled` Status-কে মানুষের পড়ার উপযোগী Label-এ দেখাও।

## Task 43: Conditional Aggregation

একটি Query-তে প্রতিটি Course-এর:

- Total Enrollment
- Enrolled Count
- Completed Count
- Dropped Count
- Average Published Score

দেখাও। `COUNT(*) FILTER (WHERE ...)` অথবা `SUM(CASE WHEN ...)` ব্যবহার করতে পারো।

---

# 13. Level 6 — Subquery ও EXISTS

**লক্ষ্য:** একটি Query-এর Result দিয়ে আরেকটি Query-তে Filtering বা Summary করা।

## Task 44: Scalar Subquery

Company-wide নয়, University-wide Average Score-এর চেয়ে বেশি Score পাওয়া Enrollment বের করো।

## Task 45: IN Subquery

CSE Department-এর Courses-এ Enroll করা Student-দের বের করো। Department ID সরাসরি Hardcode না করে Subquery ব্যবহার করো।

## Task 46: NOT IN ও NULL সতর্কতা

একটি Query দিয়ে Enrollment নেই এমন Student খুঁজে দেখো। `NOT IN` ব্যবহারের ক্ষেত্রে Subquery Result-এ NULL থাকলে কী সমস্যা হতে পারে, ব্যাখ্যা করো।

## Task 47: EXISTS

যেসব Student অন্তত একটি Course-এ Enroll করেছে, তাদের `EXISTS` দিয়ে বের করো।

## Task 48: NOT EXISTS

যেসব Course-এ কোনো Student Enroll করেনি, সেগুলো `NOT EXISTS` দিয়ে বের করো।

## Task 49: FROM Subquery / Derived Table

প্রথমে প্রতিটি Course-এর Average Score বের করে Derived Table তৈরি করো। Outer Query দিয়ে Average 80-এর বেশি Course Filter করো।

## Task 50: HAVING Subquery

যেসব Department-এর Student Count University-wide Average Department Student Count-এর চেয়ে বেশি, সেগুলো বের করো।

## Task 51: Correlated Subquery

প্রত্যেক Course-এর Average Score-এর চেয়ে বেশি Score পাওয়া Student-দের বের করো। Inner Query-তে Outer Query-এর `course_id` ব্যবহার করতে হবে।

## Task 52: JOIN বনাম Subquery

একই Business Question JOIN এবং Subquery—দুই পদ্ধতিতে সমাধান করো। Readability ও Execution Plan তুলনা করো।

---

# 14. Level 7 — SQL/PLpgSQL Functions

**লক্ষ্য:** Reusable Database Logic তৈরি করা।

## Task 53: SQL Function — মোট Student Count

`fn_total_students()` নামে Function তৈরি করো, যেটি মোট Student Count `BIGINT` হিসেবে Return করবে।

## Task 54: Parameter-সহ Function

`fn_department_student_count(p_department_id INT)` তৈরি করো, যেটি নির্দিষ্ট Department-এর Student Count Return করবে।

## Task 55: Course Enrollment Count

`fn_course_enrollment_count(p_course_id INT)` তৈরি করো। Status `enrolled` ও `completed`—এই দুইটিকে Seat Occupied হিসেবে Count করবে।

## Task 56: PL/pgSQL Function ও IF/ELSE

`fn_score_label(p_score NUMERIC)` তৈরি করো। Score অনুযায়ী A/B/C/D/F এবং NULL হলে Pending Return করবে। SQL Function বা PL/pgSQL—যেকোনো একটি ব্যবহার করতে পারো; দুই পদ্ধতির পার্থক্য লিখবে।

## Task 57: Function Replace ও Drop

- `CREATE OR REPLACE FUNCTION` দিয়ে Logic পরিবর্তন করো।
- `DROP FUNCTION` করার সময় Parameter Type কেন উল্লেখ করতে হতে পারে, তা পরীক্ষা করো।

## Task 58: Function বনাম Trigger

কোন Logic নিজে `SELECT function_name()` Call করে চালাতে হয়, আর কোন Logic Trigger Event ঘটলে Automatic চলে—নিজের উদাহরণ দিয়ে ব্যাখ্যা করো।

---

# 15. Level 8 — Views

**লক্ষ্য:** বারবার ব্যবহৃত Reporting Query-কে View হিসেবে সংরক্ষণ করা।

## Task 59: Student Enrollment View

`v_student_enrollments` নামে View তৈরি করো, যাতে Student Name, Course Title, Department Name, Enrollment Status ও Score থাকবে।

## Task 60: Course Summary View

`v_course_summary` তৈরি করো, যাতে Course Code, Title, Department, Instructor, Occupied Enrollment Count, Available Seats এবং Average Score থাকবে।

## Task 61: View Query

View-কে সাধারণ Table-এর মতো SELECT করে Filter, Sort ও Pagination করো।

## Task 62: View-এর সীমাবদ্ধতা

একটি View কি আলাদা করে সব Data Copy করে রাখে? সাধারণ View ও Materialized View-এর পার্থক্য নিজের ভাষায় ব্যাখ্যা করো। Materialized View এখন Optional Reading; এই Assignment-এ তৈরি করা বাধ্যতামূলক নয়।

---

# 16. Level 9 — Triggers ও Audit Logging

**লক্ষ্য:** Database Event ঘটলে স্বয়ংক্রিয়ভাবে History সংরক্ষণ করা।

`enrollment_audit_logs` Table ও Function তৈরি করার পর Trigger যুক্ত করবে।

## Task 63: Audit Trigger Function

`fn_log_enrollment_changes()` নামে `RETURNS TRIGGER` Function তৈরি করো।

- `TG_OP = 'UPDATE'` হলে OLD এবং NEW Row JSONB-তে Save করবে।
- `TG_OP = 'DELETE'` হলে OLD Row Save করবে এবং `new_data` NULL রাখবে।
- Operation Type হিসেবে UPDATE বা DELETE রাখবে।
- UPDATE-এর ক্ষেত্রে `RETURN NEW`; DELETE-এর ক্ষেত্রে `RETURN OLD` করবে।

## Task 64: Trigger তৈরি

`trg_enrollment_audit` নামে `AFTER UPDATE OR DELETE` Trigger তৈরি করো। `FOR EACH ROW` ব্যবহার করবে।

## Task 65: Trigger Test — UPDATE

একটি Enrollment-এর Status `enrolled` থেকে `completed` করো। Audit Table-এ Old Status ও New Status এসেছে কি না যাচাই করো।

## Task 66: Trigger Test — DELETE

একটি Test Enrollment Delete করো। Audit Table-এ Delete হওয়া Enrollment-এর `old_data` সংরক্ষিত হয়েছে কি না যাচাই করো।

## Task 67: Audit JSON Query

`old_data ->> 'status'` এবং `new_data ->> 'status'` দিয়ে আগের ও নতুন Status বের করো।

## Task 68: OLD, NEW ও TG_OP ব্যাখ্যা

INSERT, UPDATE ও DELETE-এর সময় OLD এবং NEW-এর Availability-এর পার্থক্য লিখবে। কেন DELETE Trigger-এ `NEW` ব্যবহার করা যাবে না?

> Trigger একই Database Transaction-এর অংশ। মূল UPDATE/DELETE Rollback হলে Trigger-এর Audit Insert-ও Rollback হবে।

---

# 17. Level 10 — Transactions ও Concurrency

**লক্ষ্য:** একাধিক সম্পর্কিত Database Operation-কে নিরাপদ Unit of Work হিসেবে চালানো।

## 17.1 Business Scenario: Student Course Enrollment

একজন Student একটি Course-এ Enroll করতে চাইলে:

1. Student আছে এবং Active কি না যাচাই করতে হবে।
2. Course আছে এবং Active কি না যাচাই করতে হবে।
3. Available Seat আছে কি না যাচাই করতে হবে।
4. Course-এর Available Seat ১ কমাতে হবে।
5. `enrollments` Table-এ Record Insert করতে হবে।
6. সব সফল হলে COMMIT করতে হবে।
7. কোনো Step ব্যর্থ হলে ROLLBACK করতে হবে।

## Task 69: BEGIN / COMMIT

একটি Test Course-এ একটি Seat Book করার জন্য:

- `BEGIN` করো।
- Course Row `SELECT ... FOR UPDATE` দিয়ে Lock করো।
- Available Seat পরীক্ষা করো।
- Seat ১ কমাও।
- Enrollment Insert করো।
- সব সফল হলে `COMMIT` করো।

## Task 70: ROLLBACK

একই Transaction-এ Seat কমানোর পর ইচ্ছাকৃতভাবে Invalid Student ID দিয়ে Enrollment Insert করো। Error হলে ROLLBACK করো। Course-এর Available Seat আগের অবস্থায় আছে কি না যাচাই করো।

## Task 71: Insufficient Seat

Available Seat 0 এমন Course-এ Enrollment করতে চেষ্টা করো। Seat Negative হতে দেওয়া যাবে না এবং Enrollment তৈরি হবে না।

## Task 72: SAVEPOINT

একটি Transaction-এ দুটি আলাদা Test Update করো। মাঝখানে SAVEPOINT তৈরি করো। `ROLLBACK TO SAVEPOINT` করে শুধু পরের Update বাতিল করো এবং বাকি পরিবর্তন Commit করো।

## Task 73: Enrollment Cancellation

একটি `enrolled` Status-এর Enrollment Cancel/Drop করলে:

- Enrollment Row Lock করবে।
- Status `dropped` করবে।
- একই Transaction-এ Course-এর Available Seat ১ বাড়াবে।
- সব সফল হলে COMMIT করবে।
- Audit Trigger Old/New Status সংরক্ষণ করবে।

## Task 74: Double Cancellation প্রতিরোধ

একই Enrollment দ্বিতীয়বার Cancel করার চেষ্টা করো। Available Seat যেন দ্বিতীয়বার না বাড়ে। `UPDATE ... WHERE status = 'enrolled' RETURNING course_id` ব্যবহার করে Row Update হয়েছে কি না পরীক্ষা করো।

## Task 75: Concurrent Booking / Race Condition

ধরো একটি Course-এ মাত্র ১টি Seat বাকি। দুটি আলাদা Database Session/Query Tab থেকে প্রায় একই সময়ে Enrollment করার চেষ্টা করো।

যাচাই করবে:

- সর্বোচ্চ একজন সফল হবে।
- দ্বিতীয় Request Seat না পেয়ে ব্যর্থ হবে।
- Available Seat Negative হবে না।
- Duplicate Enrollment হবে না।

**Hint:** Course Row-তে `SELECT ... FOR UPDATE` ব্যবহার করতে পারো। বিকল্পভাবে Atomic Update ব্যবহার করো:

```sql
UPDATE courses
SET available_seats = available_seats - 1
WHERE id = $1
  AND available_seats > 0
RETURNING id, available_seats;
```

শুধু একটি Row Return হলে পরের Enrollment Insert করবে। Row Return না হলে Booking প্রত্যাখ্যান করবে।

## Task 76: ACID ব্যাখ্যা

তোমার Enrollment Workflow থেকে Atomicity, Consistency, Isolation ও Durability—প্রতিটির বাস্তব উদাহরণ লেখো।

## Task 77: Isolation Level

`SHOW transaction_isolation;` চালাও। PostgreSQL-এর Default Isolation Level কী? `READ COMMITTED` এবং `SERIALIZABLE`-এর পার্থক্য লিখো। Serializable Failure হলে Application-এ Retry Strategy কেন দরকার?

---

# 18. Level 11 — Indexing ও Query Performance

**লক্ষ্য:** Search/Join-এর জন্য উপযুক্ত Index বেছে নেওয়া এবং Query Planner-এর সিদ্ধান্ত বোঝা।

## Task 78: Existing Index পরীক্ষা

`pg_indexes` থেকে `students`, `courses`, `enrollments` Table-এর Index List বের করো। Primary Key ও UNIQUE Constraint-এর কারণে তৈরি Index শনাক্ত করো।

## Task 79: Foreign Key Column Index

প্রয়োজন অনুযায়ী নিচের Column-এ Index তৈরি করো:

- `students.department_id`
- `courses.department_id`
- `courses.instructor_id`
- `enrollments.course_id`

মনে রাখবে: PostgreSQL Referencing Foreign Key Column-এ স্বয়ংক্রিয়ভাবে Index তৈরি করে না। Primary Key ও Unique Constraint-এর Index আবার আলাদা করে তৈরি করবে না।

## Task 80: Composite Index

`students(department_id, age)`-এর ওপর Composite Index তৈরি করো। কোন Query এই Index-এর জন্য ভালো Candidate এবং শুধু দ্বিতীয় Column দিয়ে Filter করলে কেন Index ততটা উপযোগী নাও হতে পারে, ব্যাখ্যা করো।

## Task 81: Partial Index

শুধু `status = 'enrolled'` Enrollment-এর জন্য `course_id`-ভিত্তিক Partial Index তৈরি করো। কোন Query Pattern-এ এটি কাজে লাগবে?

## Task 82: Expression Index

`LOWER(email)`-এর ওপর Index তৈরি করো। `WHERE LOWER(email) = LOWER(...)` Query-তে এটি কীভাবে কাজে আসতে পারে?

## Task 83: EXPLAIN ও EXPLAIN ANALYZE

একটি Filter Query Index তৈরি করার আগে এবং পরে পরীক্ষা করো। `Seq Scan`, `Index Scan`, `Bitmap Index Scan`, `Execution Time` এবং `Planning Time` চিহ্নিত করো।

## Task 84: Query Planner-এর সিদ্ধান্ত

ছোট Table-এ Index থাকার পরও PostgreSQL কেন Sequential Scan বেছে নিতে পারে? নিজের ভাষায় ব্যাখ্যা করো।

## Task 85: Index Trade-off

একটি অপ্রয়োজনীয় Index তৈরি করে INSERT/UPDATE-এ অতিরিক্ত Index Maintenance-এর ধারণা ব্যাখ্যা করো। এরপর Index Drop করো। সব Column-এ Index তৈরি করা কেন ভালো Design নয়?

## Task 86: Seat Counter Consistency Check

প্রতিটি Course-এর জন্য নিচের দুইটি Value তুলনা করো:

- `courses.available_seats`
- `capacity - occupied enrollment count`

Occupied Status হিসেবে `enrolled` ও `completed` ধরবে। কোনো পার্থক্য থাকলে কোন Transaction ভুল হয়েছে তা তদন্ত করবে।

> Sample Table ছোট, তাই Index তৈরি করলেই Performance Improvement দৃশ্যমান নাও হতে পারে। Optionalভাবে `generate_series()` দিয়ে Test Student Data বাড়িয়ে `ANALYZE students;` চালিয়ে পরীক্ষা করতে পারো। Benchmark-এর ফল নির্দিষ্টভাবে Index Scan হবে—এমন নিশ্চয়তা নেই; Query Planner Cost অনুযায়ী সিদ্ধান্ত নেয়।

---

# 19. Level 12 — Integrated Backend Tasks

**লক্ষ্য:** PostgreSQL Query-কে বাস্তব Node.js/TypeScript Backend Workflow-তে ব্যবহার করা।

তুমি `pg` Package দিয়ে Express Controller তৈরি করবে। Connection Pool থেকে একটি Client নিয়ে একই Transaction-এর সব Query চালাতে হবে।

## Task 87: Connection ও Transaction Pattern

নিচের Pattern অনুসরণ করে Controller তৈরি করো:

```typescript
const client = await pool.connect();

try {
  await client.query("BEGIN");

  // একই client দিয়ে সব SQL Query

  await client.query("COMMIT");
} catch (error) {
  await client.query("ROLLBACK");
  throw error;
} finally {
  client.release();
}
```

**গুরুত্বপূর্ণ:** একই Transaction-এর মধ্যে `pool.query()` দিয়ে আলাদা আলাদা Query চালাবে না। একই `client` ব্যবহার করবে। বাস্তব Code-এ BEGIN ব্যর্থ হলে বা Connection হারিয়ে গেলে Error Handling-ও বিবেচনা করবে।

## Task 88: Enrollment API

Endpoint:

```text
POST /api/v1/courses/:courseId/enrollments
```

কাজ:

- Authenticated Student শনাক্ত করবে।
- Course ও Student Active কি না যাচাই করবে।
- Seat Lock/Atomic Update করবে।
- Enrollment Insert করবে।
- Error হলে Rollback করবে।
- Commit সফল হওয়ার পরেই Success Response পাঠাবে।

## Task 89: Cancellation API

Endpoint:

```text
PATCH /api/v1/enrollments/:enrollmentId/cancel
```

কাজ:

- Enrollment-এর মালিক/অনুমোদিত Admin যাচাই করবে।
- একই Enrollment দ্বিতীয়বার Cancel হতে দেবে না।
- Status Update এবং Seat ফেরত দেওয়া একই Transaction-এ করবে।
- Trigger Audit Log তৈরি করছে কি না যাচাই করবে।

## Task 90: Course Report API

Endpoint:

```text
GET /api/v1/reports/courses
```

Query Parameter:

- `departmentId`
- `page`
- `limit`
- `sortBy`
- `order`

Parameterized Query ব্যবহার করবে। User Input সরাসরি SQL String-এর সঙ্গে Concatenate করবে না। `sortBy` ও `order`-এর মতো SQL Identifier/Keyword Allowlist দিয়ে Validate করবে; কারণ এগুলো সাধারণ `$1` Parameter দিয়ে Bind করা যায় না।

## Task 91: Error Mapping

নিচের পরিস্থিতির জন্য উপযুক্ত HTTP Response নির্ধারণ করো:

- Course পাওয়া যায়নি।
- Seat নেই।
- Duplicate Enrollment।
- Invalid Student/Course ID।
- Database Constraint Violation।
- Unexpected Server Error।

Database-এর Internal Error Message সরাসরি User-কে দেখাবে না।

---

# 20. Debugging Challenges

নিচের প্রতিটি Query/Design-এ ইচ্ছাকৃত ভুল বা সম্ভাব্য সমস্যা রয়েছে। নিজে Debug করবে।

## Challenge 1: ভুল JOIN

```sql
SELECT s.full_name, d.department_name
FROM students s
JOIN departments d ON s.id = d.id;
```

কেন ভুল Result হতে পারে? সঠিক Foreign Key Condition কী?

## Challenge 2: NULL Comparison

```sql
SELECT * FROM enrollments WHERE score = NULL;
```

কেন এটি সঠিকভাবে কাজ করে না? Correct Query লেখো।

## Challenge 3: LEFT JOIN Count

```sql
SELECT d.department_name, COUNT(*)
FROM departments d
LEFT JOIN students s ON s.department_id = d.id
GROUP BY d.id, d.department_name;
```

Empty Department-এর Count 1 কেন হতে পারে? সঠিক Count কীভাবে করবে?

## Challenge 4: Duplicate Enrollment

একই Student-Course Pair দ্বিতীয়বার Insert করো। কোন Constraint Error হয়? Backend-এ কীভাবে Friendly Error Response দেবে?

## Challenge 5: Missing Transaction

প্রথমে Available Seat কমাও, তারপর Enrollment Insert করো। Insert ব্যর্থ হলে Seat কেন ভুল থাকে? একই কাজ Transaction দিয়ে ঠিক করো।

## Challenge 6: Wrong DELETE Trigger Variable

DELETE Trigger Function-এ `NEW.course_id` ব্যবহার করলে কী সমস্যা হবে? `OLD` কেন ব্যবহার করতে হবে?

## Challenge 7: Trigger তৈরি হয়েছে, কিন্তু কাজ করছে না

Function তৈরি করেছ, কিন্তু `CREATE TRIGGER` চালাওনি। কেন Function নিজে থেকে Execute হবে না?

## Challenge 8: Wrong Function Return Declaration

```sql
CREATE FUNCTION fn_count()
RETURN INT
LANGUAGE SQL
AS $$ SELECT COUNT(*) FROM students; $$;
```

Syntax ঠিক করো। `COUNT(*)`-এর Return Type কী হওয়া উচিত?

## Challenge 9: Wrong Table Name

একটি Function `DELETE FROM employee` চালাচ্ছে, কিন্তু প্রকৃত Table `trigger_employees`। Error শনাক্ত করো।

## Challenge 10: Duplicate Count after Multiple JOIN

একটি Department-এ ৩ জন Student ও ৪টি Course আছে। দুই Table একসঙ্গে Join করলে Count কেন ১২ হতে পারে? Pre-Aggregation দিয়ে সমাধান করো।

## Challenge 11: Function Call-এর ভেতরের Parameter

একটি Function-এর Parameter `p_student_id`। Function-এর ভেতরে `$1` এবং Parameter Name—দুই পদ্ধতির মানে কী? Consistent Naming ব্যবহার করো।

## Challenge 12: Overbooking

Backend আগে SELECT করে Seat Check করে, পরে UPDATE করে। দুই Request একসঙ্গে এলে কী Race Condition হতে পারে? Row Lock বা Atomic UPDATE দিয়ে সমাধান করো।

---

# 21. Final Project Challenge

## University Academic & Enrollment Management Report

Management-এর জন্য একটি Report তৈরি করো। প্রতিটি Course-এর জন্য নিচের Column দেখাতে হবে:

- Department Name
- Course Code ও Title
- Instructor Name; NULL হলে `Not Assigned`
- Course Capacity
- Available Seats
- Occupied Enrollment Count
- Completed Count
- Average Published Score
- Highest Published Score
- Lowest Published Score
- Course Status Label (`Open`, `Full`, `Inactive`)

### Business Rules

1. কোনো Enrollment না থাকা Course-ও Report-এ থাকবে।
2. Instructor NULL হলে `Not Assigned` দেখাবে।
3. Available Seat 0 হলে `Full` দেখাবে।
4. Course Inactive হলে `Inactive` দেখাবে।
5. অন্যথায় `Open` দেখাবে।
6. NULL Score Average/Highest/Lowest Calculation-এ গণনা হবে না।
7. Enrollment Count 0 হলে 0 দেখাবে।
8. Average Score Descending Order-এ সাজাবে; সমান হলে Course ID Ascending Order।
9. প্রতি Page-এ ৫টি Course দেখানোর Pagination তৈরি করবে।
10. Query-তে সঠিক JOIN, GROUP BY, Aggregate, CASE, COALESCE এবং Pagination ব্যবহার করবে।

### Final Project-এর অতিরিক্ত কাজ

1. Report-টিকে View হিসেবে তৈরি করো।
2. প্রয়োজনীয় Index তৈরি করো এবং `EXPLAIN ANALYZE` চালাও।
3. Enrollment ও Cancellation-এর জন্য Transaction তৈরি করো।
4. Audit Trigger দিয়ে Enrollment Status History সংরক্ষণ করো।
5. Node.js API থেকে Enrollment ও Report Endpoint তৈরি করো।
6. README-তে Data Model, Business Rules এবং গুরুত্বপূর্ণ Query-এর ব্যাখ্যা লিখো।

---

# 22. Optional SaaS Multi-Tenant Challenge

এই অংশটি Core Assignment শেষ করার পর করবে। এটি SaaS Database Design-এর পরবর্তী ধাপ।

ধরো, একই Software অনেক University/Organization ব্যবহার করবে। প্রত্যেক Organization-এর Student, Instructor, Department ও Course আলাদা থাকবে। এক Organization যেন অন্য Organization-এর Data দেখতে বা পরিবর্তন করতে না পারে।

## Design Questions

1. `organizations` নামে Table তৈরি করলে কী Column থাকবে?
2. `students`, `departments`, `courses`-এ `organization_id` কেন দরকার?
3. একটি Email কি পুরো SaaS-এ Unique হবে, নাকি একই Organization-এর মধ্যে Unique হবে? Business Rule নির্ধারণ করো।
4. `UNIQUE (organization_id, email)` কখন প্রয়োজন হবে?
5. Foreign Key এমনভাবে কীভাবে Design করবে, যাতে এক Organization-এর Student অন্য Organization-এর Course-এ Enroll করতে না পারে?
6. প্রতিটি API Query-তে Tenant/Organization Scope কীভাবে নিশ্চিত করবে?
7. PostgreSQL Row Level Security (RLS) কী সমস্যা সমাধান করতে পারে? এটি কীভাবে পরীক্ষা করবে?
8. Audit Log-এ `organization_id` ও Actor/User ID রাখা কেন প্রয়োজন?

> **Security Rule:** শুধু Frontend-এ Organization Filter করলেই Tenant Isolation নিশ্চিত হয় না। Backend-এর প্রতিটি Query-তে Tenant Scope এবং Database Constraint/RLS-এর মতো Defense-in-Depth বিবেচনা করতে হবে। এই Challenge-এ আগে ER Diagram ও Migration Plan তৈরি করো; Core Assignment-এর Schema একবারে না বদলে আলাদা Branch/Database-এ পরীক্ষা করো।

---

# 23. GitHub Submission Structure

```text
postgresql-university-course-management/
│
├── README.md
│
├── sql/
│   ├── 01_create_database.sql
│   ├── 02_create_tables.sql
│   ├── 03_insert_seed_data.sql
│   ├── 04_data_integrity_checks.sql
│   ├── 05_select_filter_sort.sql
│   ├── 06_insert_update_delete_alter.sql
│   ├── 07_joins.sql
│   ├── 08_aggregates_group_by.sql
│   ├── 09_null_case_subqueries.sql
│   ├── 10_functions.sql
│   ├── 11_views.sql
│   ├── 12_triggers_audit.sql
│   ├── 13_transactions.sql
│   ├── 14_indexes_performance.sql
│   └── 15_final_report.sql
│
├── backend/
│   ├── src/
│   │   ├── config/db.ts
│   │   ├── controllers/enrollment.controller.ts
│   │   ├── controllers/report.controller.ts
│   │   ├── routes/enrollment.route.ts
│   │   └── middleware/
│   └── README.md
│
└── screenshots/
    ├── schema.png
    ├── join-report.png
    ├── audit-log.png
    ├── transaction-test.png
    └── explain-analyze.png
```

## Submission Rules

1. Setup SQL ও Sample Data আলাদা File-এ রাখবে।
2. প্রতিটি Task-এর Query-র আগে Comment দিয়ে Task Number লিখবে।
3. `SELECT *`-এর বদলে প্রয়োজনীয় Column নির্বাচন করবে।
4. Parameterized Query ব্যবহার করবে।
5. একই Transaction-এর সব Query একই `pg` Client দিয়ে চালাবে।
6. Error হলে Rollback এবং শেষে Connection Release নিশ্চিত করবে।
7. Trigger, Function, View ও Index-এর SQL আলাদা File-এ রাখবে।
8. গুরুত্বপূর্ণ Result ও EXPLAIN Plan-এর Screenshot রাখতে পারো।
9. প্রতিটি কঠিন Query-এর পাশে কেন ওই পদ্ধতি ব্যবহার করেছ লিখবে।
10. Query কাজ করলেও Data Integrity Test না করে Task Complete ধরবে না।

---

# 24. Assessment Checklist ও Rubric

## Knowledge Checklist

- [ ] Relationship ও ER Diagram ব্যাখ্যা করতে পারি।
- [ ] PK, FK, UNIQUE, CHECK, NOT NULL ও DEFAULT বুঝি।
- [ ] Normalization এবং Junction Table-এর উদ্দেশ্য বুঝি।
- [ ] SELECT, Filtering, Pattern Matching ও Sorting লিখতে পারি।
- [ ] INSERT, UPDATE, DELETE ও ALTER TABLE নিরাপদে করতে পারি।
- [ ] INNER, LEFT, RIGHT ও FULL JOIN লিখতে পারি।
- [ ] Aggregate, GROUP BY ও HAVING ব্যবহার করতে পারি।
- [ ] NULL ও COALESCE-এর পার্থক্য বুঝি।
- [ ] CASE দিয়ে Conditional Result তৈরি করতে পারি।
- [ ] Scalar, IN, EXISTS, FROM ও Correlated Subquery বুঝি।
- [ ] SQL ও PL/pgSQL Function তৈরি করতে পারি।
- [ ] Trigger Function ও Trigger-এর পার্থক্য বুঝি।
- [ ] OLD, NEW ও TG_OP ব্যবহার করতে পারি।
- [ ] Audit Log তৈরি করতে পারি।
- [ ] BEGIN, COMMIT, ROLLBACK ও SAVEPOINT ব্যবহার করতে পারি।
- [ ] ACID Properties ব্যাখ্যা করতে পারি।
- [ ] Row Lock/Atomic UPDATE দিয়ে Overbooking ঠেকাতে পারি।
- [ ] B-tree, Composite, Partial ও Expression Index বুঝি।
- [ ] EXPLAIN ANALYZE পড়তে পারি।
- [ ] Backend-এ একই Connection দিয়ে Transaction চালাতে পারি।

## Suggested Scoring

| অংশ | নম্বর |
|---|---:|
| Schema, Relationship ও Constraints | 15 |
| SELECT, CRUD ও Filtering | 10 |
| JOIN ও Aggregate Reports | 15 |
| NULL, CASE ও Subquery | 15 |
| Functions, Views ও Triggers | 15 |
| Transactions ও Concurrency | 15 |
| Indexing ও Performance | 10 |
| Documentation ও GitHub Submission | 5 |
| **মোট** | **100** |

**নিজের মান যাচাই:** 70-এর কম হলে দুর্বল Level পুনরায় Practice করো। 70–84 হলে ভালো Foundation তৈরি হয়েছে। 85 বা তার বেশি হলে Final Project ও SaaS Challenge-এ এগিয়ে যাও। শুধু নম্বর নয়—ভুল Query Debug করতে পারা এবং কেন ভুল হয়েছিল ব্যাখ্যা করতে পারাই আসল দক্ষতা।

---

# 25. নিজের Progress Track করো

| Level | Task | Status |
|---|---|---|
| Setup | Schema ও Sample Data | Not Started |
| Level 1 | Task 8–15: SELECT ও Filtering | Not Started |
| Level 2 | Task 16–20: CRUD ও ALTER | Not Started |
| Level 3 | Task 21–30: JOIN | Not Started |
| Level 4 | Task 31–39: Aggregate | Not Started |
| Level 5 | Task 40–43: NULL ও CASE | Not Started |
| Level 6 | Task 44–52: Subquery | Not Started |
| Level 7 | Task 53–58: Functions | Not Started |
| Level 8 | Task 59–62: Views | Not Started |
| Level 9 | Task 63–68: Triggers ও Audit | Not Started |
| Level 10 | Task 69–77: Transactions | Not Started |
| Level 11 | Task 78–86: Indexing | Not Started |
| Level 12 | Task 87–91: Backend Integration | Not Started |
| Debugging | Challenge 1–12 | Not Started |
| Final Project | Academic & Enrollment Report | Not Started |
| SaaS Extension | Multi-Tenant Design | Not Started |

---

## শেষ কথা

এই Assignment-এর উদ্দেশ্য ৯১টি Task শেষ করা নয়; বরং একটি Database-এর সম্পূর্ণ জীবনচক্র বোঝা:

1. **Design:** কোন Entity থাকবে এবং কীভাবে Relationship তৈরি হবে?
2. **Protect:** Constraint দিয়ে ভুল Data কীভাবে আটকাবে?
3. **Query:** JOIN, Subquery ও Aggregate দিয়ে প্রয়োজনীয় তথ্য কীভাবে বের করবে?
4. **Reuse:** Function ও View দিয়ে বারবার ব্যবহৃত Logic কীভাবে সংরক্ষণ করবে?
5. **Automate:** Trigger দিয়ে Audit History কীভাবে রাখবে?
6. **Protect Transactions:** একাধিক Operation একসঙ্গে সফল বা ব্যর্থ কীভাবে করবে?
7. **Control Concurrency:** একই সময়ে অনেক User কাজ করলে Data কীভাবে Consistent রাখবে?
8. **Optimize:** Index ও EXPLAIN ANALYZE দিয়ে Query Performance কীভাবে পরীক্ষা করবে?
9. **Integrate:** Backend API থেকে নিরাপদে Database ব্যবহার করবে কীভাবে?
10. **Scale Toward SaaS:** Tenant Isolation, Authorization ও Auditability কীভাবে Design করবে?

**কাজের প্রস্তাবিত ক্রম:** প্রথমে Setup ও Level 1–4 শেষ করো। এরপর NULL, Subquery, Function ও View করো। তারপর Trigger ও Transaction ভালোভাবে Practice করো। সবশেষে Indexing, Backend Integration এবং Optional SaaS Challenge করো।

কোনো Task আটকে গেলে সরাসরি Solution কপি না করে প্রথমে Error Message, Query, প্রত্যাশিত Result এবং পাওয়া Result লিখে Debug করার চেষ্টা করবে। এই অভ্যাসই তোমাকে শুধু SQL ব্যবহারকারী নয়, একজন ভালো Database Engineer হতে সাহায্য করবে।
