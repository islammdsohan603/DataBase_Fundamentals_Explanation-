# PostgreSQL Practical Assignment — INNER JOIN & Relational Queries

> **আগের নোটের ধারাবাহিকতা:** PostgreSQL Essentials — Part 2: INNER JOIN  
> **Assignment Level:** Beginner → Intermediate → Advanced Challenge  
> **ভাষা:** বাংলা  
> **Project:** University Management & Course Enrollment System  
> **মূল লক্ষ্য:** একাধিক সম্পর্কিত Table থেকে বাস্তব প্রয়োজন অনুযায়ী Data বের করা, Filter করা, Group করা এবং Report তৈরি করা।

---

## সূচিপত্র

1. [Assignment-এর উদ্দেশ্য](#1-assignment-এর-উদ্দেশ্য)
2. [কোন বিষয়গুলো অনুশীলন করবে](#2-কোন-বিষয়গুলো-অনুশীলন-করবে)
3. [Project Scenario](#3-project-scenario)
4. [Database Relationship](#4-database-relationship)
5. [Database Setup](#5-database-setup)
6. [Sample Data Insert](#6-sample-data-insert)
7. [শুরু করার আগে Data যাচাই](#7-শুরু-করার-আগে-data-যাচাই)
8. [Level 1 — Basic INNER JOIN](#8-level-1--basic-inner-join)
9. [Level 2 — JOIN-এর সঙ্গে Filtering ও Sorting](#9-level-2--join-এর-সঙ্গে-filtering-ও-sorting)
10. [Level 3 — Multiple Table JOIN](#10-level-3--multiple-table-join)
11. [Level 4 — JOIN, GROUP BY ও Aggregate Functions](#11-level-4--join-group-by-ও-aggregate-functions)
12. [Level 5 — LEFT JOIN ও Unmatched Records](#12-level-5--left-join-ও-unmatched-records)
13. [Level 6 — JOIN, Subquery ও Advanced Reports](#13-level-6--join-subquery-ও-advanced-reports)
14. [Debugging Challenges](#14-debugging-challenges)
15. [নিজে যাচাই করার Test Cases](#15-নিজে-যাচাই-করার-test-cases)
16. [Submission Requirements](#16-submission-requirements)
17. [Assessment Checklist](#17-assessment-checklist)
18. [Common Mistakes](#18-common-mistakes)
19. [Final Challenge](#19-final-challenge)
20. [নিজের Progress Track করো](#20-নিজের-progress-track-করো)

---

# 1. Assignment-এর উদ্দেশ্য

এই Assignment-এ তুমি একটি ছোট University Management Database নিয়ে কাজ করবে। এখানে শিক্ষার্থী, Department, Instructor, Course এবং Course Enrollment-এর তথ্য আলাদা আলাদা Table-এ রাখা হবে। তোমার কাজ হবে Foreign Key Relationship ব্যবহার করে প্রয়োজনীয় Data একসঙ্গে বের করা।

এই Assignment শেষ করলে তুমি যেন:

- `INNER JOIN` দিয়ে দুটি Table-এর সম্পর্কিত Data বের করতে পারো।
- `ON` Clause দিয়ে সঠিক Matching Condition লিখতে পারো।
- Table Alias ব্যবহার করে Query পরিষ্কার রাখতে পারো।
- তিনটি বা তার বেশি Table JOIN করতে পারো।
- JOIN-এর সঙ্গে `WHERE`, `ORDER BY`, `LIMIT` ও `OFFSET` ব্যবহার করতে পারো।
- JOIN-এর সঙ্গে `COUNT`, `AVG`, `SUM`, `MIN` ও `MAX` ব্যবহার করতে পারো।
- `GROUP BY` ও `HAVING` দিয়ে Summary Report তৈরি করতে পারো।
- `INNER JOIN` এবং `LEFT JOIN`-এর পার্থক্য বাস্তব Query-তে বুঝতে পারো।
- Many-to-Many Relationship-এর Junction Table ব্যবহার করতে পারো।
- Query-তে Duplicate Row, NULL এবং ভুল Join Condition শনাক্ত করতে পারো।

**গুরুত্বপূর্ণ:** এই Assignment-এর মূল লক্ষ্য Query মুখস্থ করা নয়। প্রতিটি Query কেন লিখছ, কোন Table থেকে Data নিচ্ছ এবং কোন Column-এর মাধ্যমে Table-গুলো যুক্ত হচ্ছে—সেটি বুঝে কাজ করবে।

---

# 2. কোন বিষয়গুলো অনুশীলন করবে

| Topic | Assignment-এ ব্যবহার |
|---|---|
| Primary Key | প্রতিটি Table-এর Record আলাদা করে শনাক্ত করা |
| Foreign Key | Table-এর মধ্যে Relationship তৈরি করা |
| One-to-Many | Department-এর অধীনে Student, Instructor ও Course রাখা |
| Many-to-Many | Student ও Course-এর মধ্যে Enrollment তৈরি করা |
| `INNER JOIN` | Matching Record একসঙ্গে আনা |
| `LEFT JOIN` | Match না থাকলেও বাম Table-এর সব Record দেখা |
| `ON` | JOIN-এর Matching Condition লেখা |
| Table Alias | `s`, `d`, `c`-এর মতো সংক্ষিপ্ত নাম ব্যবহার |
| `WHERE` | নির্দিষ্ট Row Filter করা |
| `ORDER BY` | Result সাজানো |
| `LIMIT` / `OFFSET` | Pagination করা |
| `COUNT`, `AVG`, `SUM`, `MIN`, `MAX` | Summary ও Calculation তৈরি |
| `GROUP BY` | একই বৈশিষ্ট্যের Row একসঙ্গে Group করা |
| `HAVING` | Aggregate Result অনুযায়ী Group Filter করা |
| `DISTINCT` | Duplicate Result বাদ দেওয়া |
| Subquery / `EXISTS` | বিকল্পভাবে সম্পর্কিত Data খুঁজে বের করা |

---

# 3. Project Scenario

তুমি একটি University Management System-এর Database Developer। University-তে একাধিক Department রয়েছে। প্রতিটি Department-এ অনেক Student ও Instructor থাকতে পারে। প্রতিটি Course একটি Department-এর অধীনে পরিচালিত হয় এবং কোনো Instructor Course পড়াতে পারেন। একজন Student একাধিক Course-এ Enroll করতে পারে এবং একটি Course-এ একাধিক Student থাকতে পারে।

তোমার Database-এ থাকবে পাঁচটি Table:

1. `departments` — Department-এর তথ্য।
2. `students` — Student-এর তথ্য।
3. `instructors` — Instructor-এর তথ্য।
4. `courses` — Course-এর তথ্য।
5. `enrollments` — কোন Student কোন Course-এ Enroll করেছে তার তথ্য।

এই Project-এ Enrollment Table হলো Students এবং Courses-এর মধ্যে Junction Table।

---

# 4. Database Relationship

নিচের Relationship Diagram-টি বুঝে তারপর SQL লিখবে।

```mermaid
erDiagram
    DEPARTMENTS ||--o{ STUDENTS : has
    DEPARTMENTS ||--o{ INSTRUCTORS : has
    DEPARTMENTS ||--o{ COURSES : offers
    INSTRUCTORS o|--o{ COURSES : teaches
    STUDENTS ||--o{ ENROLLMENTS : makes
    COURSES ||--o{ ENROLLMENTS : receives

    DEPARTMENTS {
        int id PK
        varchar department_name
    }
    STUDENTS {
        int id PK
        varchar full_name
        varchar email
        int age
        int department_id FK
    }
    INSTRUCTORS {
        int id PK
        varchar full_name
        varchar email
        int department_id FK
    }
    COURSES {
        int id PK
        varchar course_code
        varchar title
        int credits
        int department_id FK
        int instructor_id FK
    }
    ENROLLMENTS {
        int student_id PK, FK
        int course_id PK, FK
        date enrolled_at
        varchar status
        numeric score
    }
```

## Relationship ব্যাখ্যা

- একটি Department-এর অধীনে অনেক Student থাকতে পারে: One-to-Many.
- একটি Department-এর অধীনে অনেক Instructor থাকতে পারে: One-to-Many.
- একটি Department অনেক Course পরিচালনা করতে পারে: One-to-Many.
- একজন Instructor একাধিক Course পড়াতে পারেন। কোনো Course-এর Instructor নির্ধারিত নাও থাকতে পারে।
- একজন Student একাধিক Course-এ Enroll করতে পারে এবং একটি Course-এ একাধিক Student থাকতে পারে: Many-to-Many.
- `enrollments` Table এই Many-to-Many Relationship তৈরি করছে।

---

# 5. Database Setup

প্রথমে একটি নতুন Database তৈরি করো। pgAdmin বা psql—যেটি ব্যবহার করো, সেখান থেকে Database তৈরি করতে পারো। উদাহরণস্বরূপ Database-এর নাম:

```sql
CREATE DATABASE university_practice;
```

Database-এ Connect হওয়ার পর নিচের Table-গুলো তৈরি করো।

> **নোট:** একই Database-এ আগে থেকে এই Table থাকলে Setup Script আবার চালানোর আগে Test Database ব্যবহার করো। নিচের Script নতুন/খালি Database-এর জন্য।

## 5.1 Departments Table

```sql
CREATE TABLE departments (
    id SERIAL PRIMARY KEY,
    department_name VARCHAR(100) NOT NULL UNIQUE
);
```

## 5.2 Students Table

```sql
CREATE TABLE students (
    id SERIAL PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    age SMALLINT CHECK (age BETWEEN 16 AND 80),
    department_id INT NOT NULL,

    CONSTRAINT fk_students_department
        FOREIGN KEY (department_id)
        REFERENCES departments(id)
        ON DELETE RESTRICT
);
```

## 5.3 Instructors Table

```sql
CREATE TABLE instructors (
    id SERIAL PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    department_id INT NOT NULL,

    CONSTRAINT fk_instructors_department
        FOREIGN KEY (department_id)
        REFERENCES departments(id)
        ON DELETE RESTRICT
);
```

## 5.4 Courses Table

```sql
CREATE TABLE courses (
    id SERIAL PRIMARY KEY,
    course_code VARCHAR(20) NOT NULL UNIQUE,
    title VARCHAR(150) NOT NULL,
    credits SMALLINT NOT NULL CHECK (credits BETWEEN 1 AND 6),
    department_id INT NOT NULL,
    instructor_id INT,

    CONSTRAINT fk_courses_department
        FOREIGN KEY (department_id)
        REFERENCES departments(id)
        ON DELETE RESTRICT,

    CONSTRAINT fk_courses_instructor
        FOREIGN KEY (instructor_id)
        REFERENCES instructors(id)
        ON DELETE SET NULL
);
```

`instructor_id` NULL হতে পারে। এর অর্থ কোনো Course-এর Instructor এখনো নির্ধারণ করা হয়নি।

## 5.5 Enrollments Table — Junction Table

```sql
CREATE TABLE enrollments (
    student_id INT NOT NULL,
    course_id INT NOT NULL,
    enrolled_at DATE NOT NULL,
    status VARCHAR(20) NOT NULL
        CHECK (status IN ('enrolled', 'completed', 'dropped')),
    score NUMERIC(5, 2)
        CHECK (score BETWEEN 0 AND 100),

    CONSTRAINT pk_enrollments
        PRIMARY KEY (student_id, course_id),

    CONSTRAINT fk_enrollments_student
        FOREIGN KEY (student_id)
        REFERENCES students(id)
        ON DELETE RESTRICT,

    CONSTRAINT fk_enrollments_course
        FOREIGN KEY (course_id)
        REFERENCES courses(id)
        ON DELETE RESTRICT
);
```

এখানে `(student_id, course_id)` হলো Composite Primary Key। একই Student একই Course-এ Duplicate Enrollment করতে পারবে না।

`score` NULL হতে পারে, কারণ কোনো Student-এর Score এখনো প্রকাশিত না-ও হতে পারে।

---

# 6. Sample Data Insert

নিচের Data-গুলো ধারাবাহিকভাবে Insert করো। ID Column-এ Value দেওয়া হয়নি, তাই `SERIAL` নিজে ID তৈরি করবে। নতুন/খালি Database-এ এই Insert Order অনুসরণ করলে ID-গুলো নিচের প্রত্যাশিত ক্রমে তৈরি হবে।

## 6.1 Departments Insert

```sql
INSERT INTO departments (department_name)
VALUES
    ('CSE'),
    ('EEE'),
    ('BBA'),
    ('English');
```

প্রত্যাশিত ID:

| id | department_name |
|---:|---|
| 1 | CSE |
| 2 | EEE |
| 3 | BBA |
| 4 | English |

## 6.2 Students Insert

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

## 6.3 Instructors Insert

```sql
INSERT INTO instructors (full_name, email, department_id)
VALUES
    ('Dr. Anisur Rahman', 'anis@example.com', 1),
    ('Farzana Rahman', 'farzana@example.com', 1),
    ('Mahmud Hasan', 'mahmud@example.com', 2),
    ('Nusrat Jahan', 'nusrat@example.com', 3),
    ('Kamal Uddin', 'kamal@example.com', 4);
```

## 6.4 Courses Insert

```sql
INSERT INTO courses (
    course_code,
    title,
    credits,
    department_id,
    instructor_id
)
VALUES
    ('CSE101', 'Introduction to Programming', 3, 1, 1),
    ('CSE201', 'Data Structures', 4, 1, 2),
    ('CSE301', 'Database Systems', 3, 1, 1),
    ('EEE101', 'Circuit Analysis', 3, 2, 3),
    ('BBA101', 'Principles of Management', 3, 3, 4),
    ('ENG101', 'Academic English', 2, 4, NULL),
    ('CSE401', 'Operating Systems', 4, 1, NULL);
```

## 6.5 Enrollments Insert

```sql
INSERT INTO enrollments (
    student_id,
    course_id,
    enrolled_at,
    status,
    score
)
VALUES
    (1, 1, '2026-01-10', 'completed', 88),
    (1, 2, '2026-01-12', 'completed', 79),
    (1, 3, '2026-02-01', 'enrolled', NULL),
    (2, 4, '2026-01-15', 'completed', 81),
    (3, 1, '2026-01-11', 'completed', 75),
    (3, 2, '2026-01-13', 'completed', 84),
    (4, 5, '2026-01-20', 'completed', 90),
    (5, 1, '2026-01-14', 'completed', 68),
    (5, 3, '2026-02-02', 'completed', 73),
    (6, 4, '2026-01-16', 'completed', 87),
    (7, 6, '2026-02-05', 'enrolled', NULL),
    (8, 5, '2026-01-21', 'completed', 77);
```

**এই Sample Data-তে ইচ্ছাকৃতভাবে কিছু বিশেষ পরিস্থিতি রাখা হয়েছে:**

- `Mim Akter` কোনো Course-এ Enroll করেনি।
- `CSE401` Course-এ এখনো কেউ Enroll করেনি।
- `Kamal Uddin` কোনো Course পড়াচ্ছেন না।
- `ENG101` এবং `CSE401`-এর Instructor NULL।
- কিছু Enrollment-এর Score NULL, কারণ Score এখনো প্রকাশিত হয়নি।

এগুলো ব্যবহার করে `INNER JOIN` ও `LEFT JOIN`-এর পার্থক্য যাচাই করবে।

---

# 7. শুরু করার আগে Data যাচাই

প্রথমে প্রতিটি Table-এ Data ঠিকমতো Insert হয়েছে কি না পরীক্ষা করো।

```sql
SELECT * FROM departments ORDER BY id;
SELECT * FROM students ORDER BY id;
SELECT * FROM instructors ORDER BY id;
SELECT * FROM courses ORDER BY id;
SELECT * FROM enrollments ORDER BY student_id, course_id;
```

মোট Row Count যাচাই:

| Table | প্রত্যাশিত Row |
|---|---:|
| departments | 4 |
| students | 9 |
| instructors | 5 |
| courses | 7 |
| enrollments | 12 |

যদি Row Count না মেলে, Assignment শুরু করার আগে Insert Script এবং Database পরীক্ষা করো।

---

# 8. Level 1 — Basic INNER JOIN

**লক্ষ্য:** দুটি Table যুক্ত করা, সঠিক `ON` Condition লেখা এবং প্রয়োজনীয় Column নির্বাচন করা।

## Task 1: Student এবং Department

`students` ও `departments` Table INNER JOIN করে নিচের Column-গুলো দেখাও:

- Student ID
- Student Name
- Department Name

**শর্ত:** শুধু Matching Student-দের দেখাবে।

## Task 2: Student-এর Basic Information

নিচের তথ্যসহ Student List তৈরি করো:

- Student Name
- Email
- Age
- Department Name

Table Alias ব্যবহার করবে।

## Task 3: Department-এর Course List

`courses` এবং `departments` JOIN করে প্রতিটি Course-এর:

- Course Code
- Course Title
- Credit
- Department Name

দেখাও।

## Task 4: Instructor এবং Department

`instructors` ও `departments` JOIN করে Instructor-এর Name, Email এবং Department Name দেখাও।

## Task 5: Course এবং Instructor

`courses` ও `instructors` JOIN করে Course Title এবং Instructor Name দেখাও।

**প্রশ্ন:** যেসব Course-এর `instructor_id` NULL, সেগুলো কেন Result-এ আসছে না? নিজের ভাষায় ব্যাখ্যা করো।

## Task 6: Enrollment-এর Student Information

`enrollments` এবং `students` JOIN করে নিচের তথ্য দেখাও:

- Student Name
- Course ID
- Enrollment Date
- Enrollment Status
- Score

---

# 9. Level 2 — JOIN-এর সঙ্গে Filtering ও Sorting

**লক্ষ্য:** JOIN Result-এর ওপর `WHERE`, `ORDER BY`, `LIMIT` ও `OFFSET` প্রয়োগ করা।

## Task 7: নির্দিষ্ট Department-এর Student

শুধু CSE Department-এর Student-দের Name, Age এবং Department Name দেখাও।

## Task 8: বয়স অনুযায়ী Filter

যেসব Student-এর বয়স ২১ বা তার বেশি, তাদের Name, Age এবং Department Name দেখাও।

## Task 9: Completed Enrollment

`students` ও `enrollments` JOIN করে শুধু `completed` Status-এর Enrollment দেখাও। Student Name, Status এবং Score দেখাবে।

## Task 10: নির্দিষ্ট Score-এর Student

Student এবং Enrollment JOIN করে যেসব প্রকাশিত Score ৮০ বা তার বেশি, তাদের Student Name, Course ID এবং Score দেখাও। NULL Score যেন Result-এ না আসে।

## Task 11: Course Credit অনুযায়ী Filter

`courses` এবং `departments` JOIN করে শুধু ৩ বা তার বেশি Credit-এর Course দেখাও।

## Task 12: Age অনুযায়ী Sorting

Student-এর Name, Age এবং Department Name দেখাও। বয়স বেশি থেকে কম সাজাবে। একই বয়স হলে Student ID অনুযায়ী Ascending Order রাখবে।

## Task 13: Top 5 Student

Student ও Department JOIN করে বয়স অনুযায়ী সবচেয়ে বেশি বয়সী ৫ জন Student দেখাও। Sorting স্থিতিশীল রাখতে Unique ID-কে অতিরিক্ত Sort Key হিসেবে ব্যবহার করবে।

## Task 14: JOIN-এর সঙ্গে Pagination

Student এবং Department JOIN করে প্রতি Page-এ ৩ জন Student দেখাবে।

- Page 1 তৈরি করো।
- Page 2 তৈরি করো।
- Page 3 তৈরি করো।

প্রতিটি Query-তে `LIMIT` ও `OFFSET` ব্যবহার করবে।

**Hint:**

```text
OFFSET = (page - 1) * limit
```

Pagination-এর সময় `ORDER BY s.id ASC` ব্যবহার করবে, যাতে Page-এর Result স্থিতিশীল থাকে।

---

# 10. Level 3 — Multiple Table JOIN

**লক্ষ্য:** তিনটি বা তার বেশি Table JOIN করে বাস্তব Report তৈরি করা।

## Task 15: Student কোন Course-এ Enroll করেছে?

নিচের তিনটি Table JOIN করো:

- `students`
- `enrollments`
- `courses`

দেখাবে:

- Student Name
- Course Code
- Course Title
- Enrollment Date
- Status

## Task 16: Student, Course এবং Department

`students`, `enrollments`, `courses` এবং `departments`—এই চারটি Table JOIN করে দেখাও:

- Student Name
- Course Title
- Course Department
- Enrollment Status

এখানে Student-এর Department এবং Course-এর Department এক নয়—তাই সঠিক Department Name কোন Table থেকে নিচ্ছ, তা খেয়াল করবে।

## Task 17: Course, Instructor এবং Department

তিনটি Table JOIN করে প্রতিটি Course-এর:

- Course Code
- Course Title
- Department Name
- Instructor Name

দেখাও। `INNER JOIN` ব্যবহার করলে Instructor NULL এমন Course Result-এ থাকবে না।

## Task 18: Complete Enrollment Report

নিচের চারটি Table JOIN করে একটি Enrollment Report তৈরি করো:

- `students`
- `enrollments`
- `courses`
- `instructors`

Report-এ Student Name, Course Title, Instructor Name, Status এবং Score থাকবে।

## Task 19: একই Query-তে একাধিক Alias

Task 18-এর Query আবার লেখো। প্রতিটি Table-এর জন্য সংক্ষিপ্ত Alias ব্যবহার করবে। Alias এমন রাখবে যেন Query পড়েই বোঝা যায় কোন Table বোঝানো হয়েছে।

## Task 20: Duplicate Result বুঝে দেখা

`students` এবং `enrollments` JOIN করে Student Name দেখাও।

এরপর শুধু Student Name-গুলো `DISTINCT` দিয়ে দেখাও।

**প্রশ্ন:** প্রথম Query-তে একই Student-এর নাম একাধিকবার আসতে পারে কেন? দ্বিতীয় Query-তে কী পরিবর্তন হলো?

---

# 11. Level 4 — JOIN, GROUP BY ও Aggregate Functions

**লক্ষ্য:** JOIN করা Data থেকে Summary, Count, Average এবং Business Report তৈরি করা।

## Task 21: Department অনুযায়ী Student Count

`departments` এবং `students` JOIN করে প্রতিটি Department-এ কতজন Student রয়েছে তা বের করো।

দেখাবে:

- Department Name
- Total Students

## Task 22: Course অনুযায়ী Enrollment Count

`courses` এবং `enrollments` JOIN করে প্রতিটি Course-এ মোট কতটি Enrollment হয়েছে তা বের করো।

দেখাবে:

- Course Title
- Total Enrollments

## Task 23: Course অনুযায়ী Average Score

প্রতিটি Course-এর Average প্রকাশিত Score বের করো। Result দুই Decimal Place-এ দেখাবে।

**Hint:** `AVG()` NULL Score স্বয়ংক্রিয়ভাবে বাদ দেয়।

## Task 24: Course অনুযায়ী Highest ও Lowest Score

প্রতিটি Course-এর:

- Highest Score
- Lowest Score
- Average Score

বের করো।

## Task 25: Department অনুযায়ী Course Count

প্রতিটি Department কতটি Course পরিচালনা করছে, তা বের করো।

## Task 26: HAVING দিয়ে Course Filter

শুধু সেই Course-গুলো দেখাও, যেগুলোতে কমপক্ষে ২টি Enrollment রয়েছে। Course Title এবং Enrollment Count দেখাবে।

## Task 27: Average Score-এর ভিত্তিতে Filter

শুধু যেসব Course-এর Average প্রকাশিত Score ৮০-এর বেশি, সেগুলো দেখাও। Result Average Score অনুযায়ী Descending Order-এ সাজাবে।

## Task 28: Instructor অনুযায়ী Course Count

`instructors` এবং `courses` JOIN করে প্রত্যেক Instructor কতটি Course পড়াচ্ছেন তা বের করো।

**প্রশ্ন:** যেসব Instructor কোনো Course পড়াচ্ছেন না, তারা INNER JOIN Result-এ কেন আসবেন না?

## Task 29: Department অনুযায়ী Total Credits

Department এবং Course JOIN করে প্রতিটি Department-এর মোট Course Credits বের করো।

## Task 30: একাধিক Aggregate Function

প্রতিটি Course-এর জন্য নিচের তথ্য এক Query-তে বের করো:

- Course Code
- Course Title
- Total Enrollment
- Average Score
- Highest Score
- Lowest Score

একটি উপযুক্ত `GROUP BY` লিখবে।

---

# 12. Level 5 — LEFT JOIN ও Unmatched Records

**লক্ষ্য:** INNER JOIN কেন কিছু Row বাদ দেয়, আর LEFT JOIN কীভাবে সেগুলো ধরে রাখে, তা বাস্তবে বোঝা।

## Task 31: সব Student দেখাও, Enrollment থাকুক বা না থাকুক

`students` থেকে সব Student দেখাবে। Enrollment থাকলে Course ID দেখাবে। Enrollment না থাকলে Course ID NULL থাকবে।

**শর্ত:** `LEFT JOIN` ব্যবহার করতে হবে।

## Task 32: কোনো Course-এ Enroll করেনি এমন Student

শুধু সেই Student-দের খুঁজে বের করো, যাদের কোনো Enrollment নেই।

**Hint:** `LEFT JOIN` এবং `WHERE ... IS NULL` ব্যবহার করতে পারো।

## Task 33: কোনো Student Enroll করেনি এমন Course

সব Course থেকে যেসব Course-এ কোনো Student Enroll করেনি, সেগুলো খুঁজে বের করো।

## Task 34: কোনো Course পড়ান না এমন Instructor

সব Instructor-এর মধ্যে যাদের কোনো Course Assigned নেই, তাদের বের করো।

## Task 35: Department-এ Student Count—কেউ না থাকলেও

সব Department দেখাবে। কোনো Department-এ Student না থাকলে Student Count 0 দেখাবে।

**Hint:** `LEFT JOIN`, `COUNT()` এবং প্রয়োজন হলে `COALESCE()` ব্যবহার করবে। `COUNT(*)` ও `COUNT(s.id)`-এর পার্থক্য বুঝে Query লিখবে।

## Task 36: INNER JOIN বনাম LEFT JOIN তুলনা

একই Student ও Enrollment Query প্রথমে INNER JOIN দিয়ে, পরে LEFT JOIN দিয়ে লেখো। দুই Result তুলনা করে নিচের প্রশ্নের উত্তর দাও:

1. কোন Query-তে সব Student এসেছে?
2. কোন Student শুধু LEFT JOIN-এ এসেছে?
3. কেন দুই Query-এর Row Count আলাদা?

---

# 13. Level 6 — JOIN, Subquery ও Advanced Reports

**লক্ষ্য:** একই সমস্যা বিভিন্ন পদ্ধতিতে সমাধান করা এবং বড় Query-র যুক্তি বোঝা।

## Task 37: নির্দিষ্ট Course-এ Enrolled Student

`Database Systems` Course-এ যেসব Student Enroll করেছে, তাদের Name ও Email দেখাও। JOIN ব্যবহার করে সমাধান করবে।

## Task 38: একই কাজ Subquery দিয়ে

Task 37-এর একই Result Subquery ব্যবহার করে বের করো। দুই পদ্ধতির Query তুলনা করো।

## Task 39: EXISTS ব্যবহার

যেসব Student অন্তত একটি Course-এ Enroll করেছে, তাদের তালিকা `EXISTS` ব্যবহার করে তৈরি করো। এরপর JOIN দিয়ে একই ধরনের Result তৈরি করে তুলনা করো।

## Task 40: Student-wise Enrollment Summary

প্রতিটি Student-এর জন্য নিচের তথ্য বের করো:

- Student Name
- Total Enrollments
- Total Completed Courses
- Average Score

যেসব Student-এর কোনো Enrollment নেই, তাদেরও Report-এ রাখতে হবে।

**Hint:** `LEFT JOIN`, Conditional Aggregation (`COUNT`/`FILTER` বা `CASE`) এবং `GROUP BY` ব্যবহার করতে পারো।

## Task 41: Department-wise Performance Report

প্রতিটি Department-এর জন্য বের করো:

- Department Name
- Total Students
- Total Enrollments
- Average Score

যেসব Department-এ কোনো Enrollment নেই, সেগুলোও Report-এ রাখার চেষ্টা করো।

**সতর্কতা:** একাধিক One-to-Many Table একসঙ্গে JOIN করলে Row Multiplication হতে পারে। যেমন Student, Enrollment এবং Course একসঙ্গে Join করার পর ভুলভাবে অন্য Aggregate যোগ করলে Count বা Sum বেড়ে যেতে পারে। Query-এর Row Shape বুঝে Aggregate করবে। প্রয়োজন হলে আগে Subquery বা CTE-তে আলাদা Summary তৈরি করে পরে JOIN করবে।

## Task 42: Top 3 Course by Average Score

যেসব Course-এ Score প্রকাশিত হয়েছে, সেগুলোর Average Score বের করে Top 3 Course দেখাও।

শর্ত:

- Average Score Descending Order.
- সমান Average হলে Course ID Ascending Order.
- শুধু প্রকাশিত Score গণনা হবে।

## Task 43: Department-এর Student ও Course একসঙ্গে Report

প্রতিটি Department-এর Student Count এবং Course Count বের করো।

**সতর্কতা:** `students` ও `courses`—দুটিই Department-এর সঙ্গে One-to-Many। সরাসরি দুটো Table Join করলে Student ও Course-এর Combination তৈরি হতে পারে এবং Count ভুল হতে পারে। আলাদা Subquery/CTE-তে Student Count ও Course Count বের করে Department-এর সঙ্গে Join করার চেষ্টা করো।

---

# 14. Debugging Challenges

নিচের Query-গুলোতে ইচ্ছাকৃতভাবে ভুল বা সমস্যা রাখা হয়েছে। তোমার কাজ হলো সমস্যা শনাক্ত করে সঠিক Query লেখা।

## Challenge 1: ভুল Join Condition

```sql
SELECT s.full_name, d.department_name
FROM students s
INNER JOIN departments d
    ON s.id = d.id;
```

**প্রশ্ন:** Query-টি কেন ভুল Result দিতে পারে? সঠিক Join Condition কী হবে?

## Challenge 2: Ambiguous Column

```sql
SELECT id, full_name, department_id
FROM students s
INNER JOIN departments d
    ON s.department_id = d.id;
```

**প্রশ্ন:** `id` কোন Table-এর Column, তা অস্পষ্ট হলে কীভাবে ঠিক করবে?

## Challenge 3: COUNT(*) বনাম COUNT(child.id)

```sql
SELECT
    d.department_name,
    COUNT(*) AS total_students
FROM departments d
LEFT JOIN students s
    ON d.id = s.department_id
GROUP BY d.id, d.department_name;
```

**প্রশ্ন:** কোনো Student নেই এমন Department-এর Count 1 দেখাতে পারে কেন? কীভাবে সঠিক Count বের করবে?

## Challenge 4: LEFT JOIN-কে ভুল করে INNER JOIN বানানো

```sql
SELECT s.full_name, e.course_id
FROM students s
LEFT JOIN enrollments e
    ON s.id = e.student_id
WHERE e.status = 'completed';
```

**প্রশ্ন:** এখানে যাদের Enrollment নেই, তারা কেন Result-এ থাকবে না? তোমার প্রয়োজন অনুযায়ী সঠিক Query লিখো।

## Challenge 5: GROUP BY Error

```sql
SELECT
    d.department_name,
    s.full_name,
    COUNT(s.id)
FROM departments d
INNER JOIN students s
    ON d.id = s.department_id
GROUP BY d.id, d.department_name;
```

**প্রশ্ন:** PostgreSQL কেন Error দিতে পারে? Query-টির উদ্দেশ্য অনুযায়ী কীভাবে ঠিক করবে?

## Challenge 6: Duplicate Count

ধরো, একটি Department-এ ৩ জন Student এবং ৪টি Course রয়েছে। তুমি Student ও Course দুটো Table-ই Department-এর সঙ্গে সরাসরি Join করে `COUNT(s.id)` এবং `COUNT(c.id)` বের করছ।

**প্রশ্ন:** Count প্রত্যাশার চেয়ে বেশি হতে পারে কেন? এই সমস্যা সমাধানে Subquery বা CTE কীভাবে সাহায্য করতে পারে?

---

# 15. নিজে যাচাই করার Test Cases

প্রতিটি Query চালানোর পর Result-এর যুক্তি যাচাই করবে। নিচের তথ্যগুলো তোমার Sample Data-এর ভিত্তিতে প্রত্যাশিত।

| Test | প্রত্যাশিত ফল |
|---|---|
| মোট Department | 4 |
| মোট Student | 9 |
| মোট Instructor | 5 |
| মোট Course | 7 |
| মোট Enrollment | 12 |
| CSE Student | 4 |
| EEE Student | 2 |
| BBA Student | 2 |
| English Student | 1 |
| Enrollment নেই এমন Student | Mim Akter |
| Enrollment নেই এমন Course | Operating Systems |
| Course পড়ান না এমন Instructor | Kamal Uddin |
| Instructor NULL এমন Course | Academic English, Operating Systems |
| CSE Department-এর Course | 4 |
| CSE101 Enrollment | 3 |
| Database Systems Enrollment | 2 |

**গুরুত্বপূর্ণ:** `INNER JOIN` দিয়ে Department-wise Student Count করলে Sample Data-তে সব Department আসবে, কারণ সব Department-এ অন্তত একজন Student আছে। কিন্তু ভবিষ্যতে Student না থাকা Department তৈরি করলে সেটি INNER JOIN Result-এ থাকবে না। সব Department দেখাতে `LEFT JOIN` প্রয়োজন হবে।

---

# 16. Submission Requirements

GitHub Repository-তে কাজ জমা দেওয়ার মতো করে সাজাবে।

প্রস্তাবিত Folder Structure:

```text
postgresql-inner-join-assignment/
│
├── README.md
│
├── sql/
│   ├── 01_create_tables.sql
│   ├── 02_insert_sample_data.sql
│   ├── 03_basic_inner_join.sql
│   ├── 04_join_filter_sort_pagination.sql
│   ├── 05_multiple_table_join.sql
│   ├── 06_group_by_aggregate.sql
│   ├── 07_left_join.sql
│   ├── 08_subquery_advanced_reports.sql
│   └── 09_debugging_challenges.sql
│
└── screenshots/
    ├── basic-join.png
    ├── multiple-join.png
    ├── group-by-report.png
    └── left-join.png
```

## জমা দেওয়ার নিয়ম

1. সব Table তৈরির SQL আলাদা File-এ রাখবে।
2. Sample Data Insert করার SQL আলাদা রাখবে।
3. প্রতিটি Task-এর Query নম্বর দিয়ে Comment লিখবে।
4. অপ্রয়োজনীয় `SELECT *` না লিখে প্রয়োজনীয় Column নির্বাচন করবে।
5. একাধিক Table ব্যবহার করলে Alias ও স্পষ্ট Join Condition লিখবে।
6. গুরুত্বপূর্ণ Query-এর Result Screenshot রাখতে পারো।
7. কোনো Task সমাধান করতে না পারলে কোথায় আটকে গেছ, Comment-এ লিখে রাখবে।

উদাহরণ:

```sql
-- Task 1: Student name with department name
SELECT
    s.id,
    s.full_name,
    d.department_name
FROM students AS s
INNER JOIN departments AS d
    ON s.department_id = d.id;
```

---

# 17. Assessment Checklist

নিজের কাজ শেষ হলে নিচের Checklist অনুসরণ করে যাচাই করো।

- [ ] পাঁচটি Table সঠিকভাবে তৈরি করেছি।
- [ ] Primary Key ও Foreign Key সঠিকভাবে ব্যবহার করেছি।
- [ ] Sample Data Insert করেছি এবং Row Count যাচাই করেছি।
- [ ] দুটি Table-এর মধ্যে INNER JOIN লিখতে পারি।
- [ ] `ON` Condition সঠিকভাবে লিখতে পারি।
- [ ] Table Alias ব্যবহার করতে পারি।
- [ ] তিন বা তার বেশি Table JOIN করতে পারি।
- [ ] JOIN-এর সঙ্গে WHERE ব্যবহার করতে পারি।
- [ ] JOIN-এর সঙ্গে ORDER BY, LIMIT ও OFFSET ব্যবহার করতে পারি।
- [ ] JOIN-এর সঙ্গে GROUP BY ও Aggregate Functions ব্যবহার করতে পারি।
- [ ] HAVING দিয়ে Group Filter করতে পারি।
- [ ] INNER JOIN ও LEFT JOIN-এর পার্থক্য ব্যাখ্যা করতে পারি।
- [ ] কোনো Matching Record না থাকলে কেন Row বাদ যায় তা বুঝি।
- [ ] Duplicate Row কেন তৈরি হচ্ছে তা ব্যাখ্যা করতে পারি।
- [ ] COUNT(*) ও COUNT(child.id)-এর পার্থক্য বুঝি।
- [ ] একাধিক One-to-Many JOIN করলে Row Multiplication কীভাবে হয় বুঝি।
- [ ] Subquery বা CTE দিয়ে Summary তৈরি করতে পারি।

---

# 18. Common Mistakes

| ভুল | কী করবে |
|---|---|
| ভুল Column দিয়ে JOIN করা | Foreign Key ও Primary Key Relationship যাচাই করবে |
| `ON` Condition বাদ দেওয়া | সঠিক Matching Condition লিখবে |
| `SELECT *` দিয়ে সব Column আনা | প্রয়োজনীয় Column নির্দিষ্ট করবে |
| `id`-এর মতো Ambiguous Column লেখা | `s.id`, `d.id`-এর মতো Alias ব্যবহার করবে |
| INNER JOIN-এ Unmatched Row আশা করা | Unmatched Row দরকার হলে LEFT JOIN বিবেচনা করবে |
| JOIN Result-এ Duplicate দেখে ভুল ভাবা | One-to-Many বা Many-to-Many Relationship বুঝবে |
| LEFT JOIN-এর পরে Child Column-এ ভুল WHERE দেওয়া | Filter-এর উদ্দেশ্য বুঝে ON ও WHERE-এর অবস্থান ঠিক করবে |
| LEFT JOIN-এ `COUNT(*)` দিয়ে Child Count করা | `COUNT(child_table.id)` ব্যবহার করবে |
| একাধিক One-to-Many Table Join করে Count বেড়ে যাওয়া | আলাদা Subquery/CTE-তে Aggregate করবে |
| GROUP BY-তে প্রয়োজনীয় Column না রাখা | SELECT-এর Non-Aggregated Column ও Grouping Rule যাচাই করবে |
| Pagination-এ ORDER BY না দেওয়া | স্থিতিশীল Sort Key ব্যবহার করবে |

---

# 19. Final Challenge

এখন তুমি একটি **University Academic Performance Report** তৈরি করবে। এটি Assignment-এর সবচেয়ে গুরুত্বপূর্ণ অংশ। এখানে আগের সবগুলো বিষয় একসঙ্গে ব্যবহার করতে হবে।

## Report-এর প্রয়োজনীয় Column

প্রতিটি Course-এর জন্য:

- Department Name
- Course Code
- Course Title
- Instructor Name
- Total Enrolled Students
- Completed Enrollments
- Average Published Score
- Highest Published Score
- Lowest Published Score

## Business Rules

1. Course-এর সঙ্গে Department-এর তথ্য অবশ্যই দেখাতে হবে।
2. Instructor নির্ধারিত না থাকলে Instructor Name হিসেবে `Not Assigned` দেখাতে হবে।
3. কোনো Course-এ Enrollment না থাকলেও সেটি Report-এ থাকতে হবে।
4. Score NULL হলে Average, Highest এবং Lowest Calculation-এ তা গণনা করা যাবে না।
5. কোনো Enrollment না থাকলে Total Enrolled Students 0 দেখাতে হবে।
6. Average Score অনুযায়ী Descending Order-এ সাজাতে হবে।
7. সমান Average Score হলে Course ID Ascending Order-এ সাজাতে হবে।
8. প্রতি Page-এ ৫টি Course দেখানোর Pagination তৈরি করতে হবে।

## তোমার কাজ

- প্রয়োজনীয় JOIN নির্বাচন করো।
- কোন Table-এর সঙ্গে INNER JOIN এবং কোন Table-এর সঙ্গে LEFT JOIN প্রয়োজন তা যুক্তিসহ নির্ধারণ করো।
- `COUNT`, `FILTER` অথবা `CASE` ব্যবহার করে প্রয়োজনীয় Count তৈরি করো।
- `AVG`, `MAX`, `MIN` ব্যবহার করো।
- `COALESCE` দিয়ে প্রয়োজনীয় Default Display তৈরি করো।
- `GROUP BY` এবং `ORDER BY` লিখো।
- `LIMIT` ও `OFFSET` দিয়ে Page 1 এবং Page 2 তৈরি করো।

**অতিরিক্ত প্রশ্ন:** এই Report তৈরি করার সময় যদি সব Table-কে সরাসরি JOIN করো, তাহলে কি প্রতিটি Aggregate সঠিক থাকবে? বিশেষ করে Course-এর সঙ্গে Enrollment ও Instructor যুক্ত করার সময় কীভাবে নিশ্চিত করবে যে Row বা Count অপ্রত্যাশিতভাবে বেড়ে যাচ্ছে না?

---

# 20. নিজের Progress Track করো

| Level | Task | Status |
|---|---|---|
| Level 1 | Task 1–6: Basic JOIN | Not Started |
| Level 2 | Task 7–14: Filtering, Sorting, Pagination | Not Started |
| Level 3 | Task 15–20: Multiple JOIN | Not Started |
| Level 4 | Task 21–30: Aggregate & GROUP BY | Not Started |
| Level 5 | Task 31–36: LEFT JOIN | Not Started |
| Level 6 | Task 37–43: Advanced Reports | Not Started |
| Debugging | Challenge 1–6 | Not Started |
| Final Challenge | Academic Performance Report | Not Started |

---

## শেষ কথা

এই Assignment শেষ করার সময় শুধু কতগুলো Query লিখতে পেরেছ সেটি গুরুত্বপূর্ণ নয়। বরং নিচের প্রশ্নগুলোর উত্তর নিজে দিতে পারছ কি না, সেটি বেশি গুরুত্বপূর্ণ:

1. কোন Table থেকে Query শুরু করা উচিত এবং কেন?
2. কোন Column দিয়ে Table-গুলো JOIN হবে?
3. INNER JOIN ব্যবহার করলে কোন Row বাদ যেতে পারে?
4. Unmatched Record প্রয়োজন হলে কোন JOIN ব্যবহার করবে?
5. Multiple JOIN করলে Result-এ Duplicate বা Row Multiplication কেন হতে পারে?
6. Aggregate Function ব্যবহারের আগে Data-এর Grain বা প্রতিটি Row কী বোঝায়, সেটি কীভাবে যাচাই করবে?
7. WHERE ও HAVING-এর মধ্যে কোনটি কখন ব্যবহার করবে?

**নিজে চেষ্টা করার নিয়ম:** প্রথমে Level 1 শেষ করবে। তারপর Level 2 ও Level 3 করবে। Level 4–6-এ যাওয়ার আগে নিশ্চিত হবে যে JOIN Condition এবং Relationship পরিষ্কারভাবে বুঝেছ। Final Challenge সমাধান করতে পারলে বাস্তব Backend Application-এর জন্য সম্পর্কিত Table থেকে Report তৈরি করার ভালো ভিত্তি তৈরি হবে।

> **Submission Tip:** নিজের SQL Query, Result Screenshot এবং যেসব জায়গায় সমস্যা হয়েছে তার ব্যাখ্যা GitHub Repository-তে রাখবে। সমাধান না বুঝে কপি করার চেয়ে একটি Query নিজে Debug করে ঠিক করা অনেক বেশি কার্যকর শেখার অভিজ্ঞতা।
