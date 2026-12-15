# Online Course Enrollment Database

A PostgreSQL practice project for managing students, courses, and course enrollments. It covers relational database design, constraints, data manipulation, aggregation, joins, and date-based queries.

## Table of Contents

- [Project Overview](#project-overview)
- [Database Design](#database-design)
- [Database Schema](#database-schema)
  - [Students](#1-students)
  - [Courses](#2-courses)
  - [Enrollments](#3-enrollments)
- [Sample Dataset](#sample-dataset)
- [Verify the Data](#verify-the-data)
- [SQL Practice Questions and Solutions](#sql-practice-questions-and-solutions)
  - [Basic Queries](#basic-queries)
  - [Update and Delete](#update-and-delete)
  - [Aggregate Functions and Grouping](#aggregate-functions-and-grouping)
  - [Foreign Key and Referential Integrity](#foreign-key-and-referential-integrity)
  - [Joins](#joins)
  - [Date and Progress Analysis](#date-and-progress-analysis)
- [Expected Records](#expected-records)
- [Notes](#notes)

---

## Project Overview

The **Online Course Enrollment Database** stores information about:

- Students registered on the learning platform.
- Courses available on the platform.
- Enrollments connecting students to the courses they take.
- Enrollment progress and payment information.

### Database Tables

| Table | Purpose |
|---|---|
| `students` | Stores student profile and contact information. |
| `courses` | Stores course titles, categories, prices, instructors, and publication years. |
| `enrollments` | Stores student-course relationships, enrollment dates, progress, and paid amounts. |

## Database Design

The database contains three related tables. The `enrollments` table connects `students` and `courses` through foreign keys.

![Online Course Enrollment Database Design](image-2.png)

### Relationship Overview

- One student can enroll in multiple courses.
- One course can have multiple enrolled students.
- The `enrollments` table represents this many-to-many relationship.
- A student can enroll in a particular course only once because of the `UNIQUE (student_id, course_id)` constraint.

---

## Database Schema

### 1. Students

Stores each student's personal and contact information.

```sql
CREATE TABLE students (
    student_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    email VARCHAR(100) NOT NULL UNIQUE,
    phone VARCHAR(20),
    country VARCHAR(50),
    enrollment_date DATE
);
```

**Key constraints**

- `PRIMARY KEY`: Uniquely identifies each student.
- `GENERATED ALWAYS AS IDENTITY`: Automatically generates the student ID.
- `NOT NULL`: Requires an email address.
- `UNIQUE`: Prevents duplicate email addresses.

### 2. Courses

Stores the courses offered on the platform.

```sql
CREATE TABLE courses (
    course_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    course_title VARCHAR(150),
    category VARCHAR(50),
    price DECIMAL(10, 2) CHECK (price > 0),
    instructor VARCHAR(100),
    published_year INTEGER
);
```

**Key constraints**

- `PRIMARY KEY`: Uniquely identifies each course.
- `GENERATED ALWAYS AS IDENTITY`: Automatically generates the course ID.
- `CHECK (price > 0)`: Ensures that the course price is greater than zero.

### 3. Enrollments

Connects students and courses while storing enrollment, progress, and payment information.

```sql
CREATE TABLE enrollments (
    enrollment_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    student_id INTEGER NOT NULL
        REFERENCES students(student_id),

    course_id INTEGER NOT NULL
        REFERENCES courses(course_id),

    enrollment_date DATE,

    progress_percentage INTEGER
        CHECK (progress_percentage BETWEEN 0 AND 100),

    paid_amount DECIMAL(10, 2)
        CHECK (paid_amount > 0),

    UNIQUE (student_id, course_id)
);
```

**Key constraints**

- `PRIMARY KEY`: Uniquely identifies each enrollment.
- `FOREIGN KEY`: Ensures that the referenced student and course exist.
- `NOT NULL`: Requires both `student_id` and `course_id`.
- `CHECK`: Keeps progress between 0 and 100.
- `CHECK`: Requires the paid amount to be greater than zero.
- `UNIQUE (student_id, course_id)`: Prevents the same student from enrolling in the same course more than once.

---

## Sample Dataset

Create the three tables before inserting the sample records.

> **Identity column note:** These tables use `GENERATED ALWAYS AS IDENTITY`, while the sample `INSERT` statements provide explicit IDs. PostgreSQL requires `OVERRIDING SYSTEM VALUE` when inserting manually supplied values into these identity columns.

### 1. Insert Students — 10 Records

```sql
INSERT INTO students (
    student_id,
    first_name,
    last_name,
    email,
    phone,
    country,
    enrollment_date
)
OVERRIDING SYSTEM VALUE
VALUES
    (1, 'Rahim', 'Uddin', 'rahim@email.com', '01711111111', 'Bangladesh', '2023-01-10'),
    (2, 'Karim', 'Ahmed', 'karim@email.com', NULL, 'Bangladesh', '2023-01-15'),
    (3, 'Sara', 'Khan', 'sara@email.com', '01822222222', 'Pakistan', '2023-02-01'),
    (4, 'John', 'Smith', 'john@email.com', NULL, 'USA', '2023-02-10'),
    (5, 'Emma', 'Brown', 'emma@email.com', '01933333333', 'UK', '2023-02-20'),
    (6, 'Ayaan', 'Ali', 'ayaan@email.com', NULL, 'India', '2023-03-05'),
    (7, 'Lina', 'Rahman', 'lina@email.com', '01644444444', 'Bangladesh', '2023-03-12'),
    (8, 'Mark', 'Taylor', 'mark@email.com', NULL, 'Australia', '2023-03-25'),
    (9, 'Sophia', 'Lee', 'sophia@email.com', '01555555555', 'USA', '2023-04-01'),
    (10, 'Daniel', 'Martinez', 'daniel@email.com', NULL, 'Spain', '2023-04-10');
```

### 2. Insert Courses — 8 Records

```sql
INSERT INTO courses (
    course_id,
    course_title,
    category,
    price,
    instructor,
    published_year
)
OVERRIDING SYSTEM VALUE
VALUES
    (1, 'Complete SQL Bootcamp', 'Database', 49.99, 'John Carter', 2021),
    (2, 'Advanced JavaScript', 'Programming', 59.99, 'Sarah Miller', 2020),
    (3, 'Python for Data Science', 'Data Science', 69.99, 'David Kim', 2022),
    (4, 'Web Development with React', 'Programming', 54.99, 'Emily Stone', 2021),
    (5, 'Machine Learning Basics', 'AI', 79.99, 'Andrew Ng', 2019),
    (6, 'Cloud Computing Fundamentals', 'Cloud', 64.99, 'James Allen', 2020),
    (7, 'UI/UX Design Essentials', 'Design', 39.99, 'Laura Scott', 2022),
    (8, 'DevOps for Beginners', 'DevOps', 74.99, 'Michael Brown', 2023);
```

### 3. Insert Enrollments — 15 Records

```sql
INSERT INTO enrollments (
    enrollment_id,
    student_id,
    course_id,
    enrollment_date,
    progress_percentage,
    paid_amount
)
OVERRIDING SYSTEM VALUE
VALUES
    (1, 1, 1, '2023-05-01', 80, 49.99),
    (2, 2, 2, '2023-05-03', NULL, 59.99),
    (3, 3, 3, '2023-05-05', 60, 69.99),
    (4, 4, 1, '2023-05-07', 100, 49.99),
    (5, 5, 4, '2023-05-10', 40, 54.99),
    (6, 6, 5, '2023-05-12', NULL, 79.99),
    (7, 7, 2, '2023-06-01', 90, 59.99),
    (8, 8, 6, '2023-06-02', 30, 64.99),
    (9, 9, 3, '2023-06-03', 70, 69.99),
    (10, 10, 7, '2023-06-04', NULL, 39.99),
    (11, 1, 8, '2023-06-05', 20, 74.99),
    (12, 2, 1, '2023-06-06', 50, 49.99),
    (13, 3, 6, '2023-06-07', NULL, 64.99),
    (14, 4, 4, '2023-06-08', 85, 54.99),
    (15, 5, 5, '2023-06-09', 60, 79.99);
```

---

## Verify the Data

Run these queries to check the inserted records:

```sql
SELECT * FROM students;

SELECT * FROM courses;

SELECT * FROM enrollments;
```

---

## SQL Practice Questions and Solutions

This section contains the SQL practice questions and answers included with the project.

### Basic Queries

**1. Display all students and their phone numbers. If the phone number is `NULL`, show `Not Provided` using `COALESCE`.**

```sql
SELECT
    student_id,
    first_name,
    last_name,
    email,
    COALESCE(phone, 'Not Provided') AS phone_number
FROM students;
```

**2. Show all courses ordered by price (highest to lowest) and limit the result to 5 courses.**

```sql
SELECT *
FROM courses
ORDER BY price DESC
LIMIT 5;
```

**3. Display courses for page 2, assuming 3 courses per page, using `LIMIT` and `OFFSET`.**

```sql
SELECT *
FROM courses
ORDER BY course_id
LIMIT 3
OFFSET 3;
```

### Update and Delete

**4. Update the price of all courses in the Programming category by increasing it 10%.**

```sql
UPDATE courses
SET price = price * 1.10
WHERE category = 'Programming';

SELECT * FROM courses;
```

**5. Delete all enrollment records where `progress_percentage` is `NULL`.**

```sql
DELETE FROM enrollments
WHERE progress_percentage IS NULL;

SELECT * FROM enrollments;
```

> **Note:** This query permanently deletes matching enrollment rows. Run a `SELECT` with the same `WHERE` condition first if you want to inspect the affected records.

### Aggregate Functions and Grouping

**6. Find the total paid amount per course category using `GROUP BY`.**

```sql
SELECT
    category,
    SUM(price) AS paid_amount
FROM courses
GROUP BY category;
```

**7. Show course categories where the average course price is greater than 60 using `HAVING`.**

```sql
SELECT
    category,
    ROUND(AVG(price), 2) AS average_price
FROM courses
GROUP BY category
HAVING AVG(price) > 60;
```

**8. Count how many students are enrolled in each course.**

```sql
SELECT
    COUNT(*) AS total_student_enrolled
FROM enrollments;
```

### Foreign Key and Referential Integrity

**9. Explain what happens if you try to insert an enrollment with a `student_id` that does not exist in the `students` table.**

If an enrollment is inserted with a `student_id` that does not exist in the `students` table, PostgreSQL generates a **Foreign Key Constraint Violation** error.

This happens because `enrollments.student_id` references `students.student_id`.

A student must exist in the `students` table before creating an enrollment record for that student. The foreign key maintains **referential integrity** and prevents invalid student references.

Example:

```sql
INSERT INTO enrollments (
    student_id,
    course_id,
    enrollment_date,
    progress_percentage
)
VALUES
    (65, 3, '2023-05-06', 89);
```

### Joins

**12. Display all courses and their enrolled students. Include courses that have no enrollments using a `RIGHT JOIN`.**

```sql
SELECT
    c.course_id,
    c.course_title,
    s.student_id,
    CONCAT_WS(' ', s.first_name, s.last_name) AS student_full_name
FROM enrollments AS e
RIGHT JOIN courses AS c
    ON e.course_id = c.course_id
LEFT JOIN students AS s
    ON e.student_id = s.student_id
ORDER BY c.course_id;
```

**13. Display all students and all courses, even if there is no matching enrollment, using a `FULL JOIN`.**

```sql
SELECT
    s.student_id,
    s.first_name,
    s.last_name,
    c.course_id,
    c.course_title,
    e.enrollment_id
FROM students AS s
FULL OUTER JOIN enrollments AS e
    ON s.student_id = e.student_id
FULL OUTER JOIN courses AS c
    ON e.course_id = c.course_id
ORDER BY s.student_id NULLS LAST, c.course_id;
```

### Date and Progress Analysis

**14. Show the number of enrollments per year based on `enrollment_date`.**

```sql
SELECT
    EXTRACT(YEAR FROM enrollment_date) AS enrollment_year,
    COUNT(*) AS total_enrollments
FROM enrollments
GROUP BY EXTRACT(YEAR FROM enrollment_date)
ORDER BY enrollment_year;
```

**15. Find the average progress percentage per course, ignoring `NULL` values.**

```sql
SELECT
    c.course_id,
    c.course_title,
    ROUND(AVG(e.progress_percentage), 2) AS average_progress
FROM courses AS c
LEFT JOIN enrollments AS e
    ON c.course_id = e.course_id
GROUP BY
    c.course_id,
    c.course_title
ORDER BY c.course_id;
```

---

## Expected Records

After successfully inserting the sample dataset, the tables should contain:

| Table | Expected Records |
|---|---:|
| `students` | 10 |
| `courses` | 8 |
| `enrollments` | 15 |
| **Total** | **33** |

## Notes

1. Create the `students` and `courses` tables before creating or inserting records into `enrollments`.
2. Insert data into `students` and `courses` before inserting data into `enrollments`, because `enrollments` contains foreign keys referencing both tables.
3. The `NULL` phone and progress values are intentional sample data.
4. The `UNIQUE (student_id, course_id)` constraint prevents duplicate enrollment records for the same student-course pair.
5. The course ID column is named `course_id` in the table definition and must use that exact name in the `INSERT` statement.
6. The supplied practice list jumps from question 9 to question 12; questions 10 and 11 were not included in the source material.
7. Review the wording of practice question 6: the supplied SQL sums `courses.price`, not the actual `enrollments.paid_amount`.
8. Review practice question 8: the supplied SQL counts all enrollment rows; it does not return a separate count for each course. A per-course result would need a course grouping.

---

**Database:** PostgreSQL  
**Project:** Online Course Enrollment Database
