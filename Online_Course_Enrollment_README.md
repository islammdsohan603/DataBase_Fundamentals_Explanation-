# Online Course Enrollment Database

A PostgreSQL database project for managing students, courses, and course enrollments. This project demonstrates relational database design, primary keys, foreign keys, identity columns, unique constraints, and check constraints.

## Table of Contents

- [Project Overview](#project-overview)
- [Database Design](#database-design)
- [Database Schema](#database-schema)
  - [1. Students](#1-students)
  - [2. Courses](#2-courses)
  - [3. Enrollments](#3-enrollments)
- [Dataset](#dataset)
  - [1. Students Data](#1-insert-students--10-records)
  - [2. Courses Data](#2-insert-courses--8-records)
  - [3. Enrollments Data](#3-insert-enrollments--15-records)
- [Verify the Data](#verify-the-data)
- [Expected Records](#expected-records)
- [Important Notes](#important-notes)

---

## Project Overview

The **Online Course Enrollment Database** stores information about:

- Students who register on the learning platform.
- Courses available on the platform.
- Enrollments that connect students with the courses they take.

### Database Tables

| Table | Description |
|---|---|
| `students` | Stores student profile and contact information. |
| `courses` | Stores course details, pricing, instructors, and publication years. |
| `enrollments` | Stores student-course enrollment records, progress, and payment amounts. |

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

**Key constraints:**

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

**Key constraints:**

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

**Key constraints:**

- `PRIMARY KEY`: Uniquely identifies each enrollment.
- `FOREIGN KEY`: Ensures that the referenced student and course exist.
- `NOT NULL`: Requires both `student_id` and `course_id`.
- `CHECK`: Keeps progress between 0 and 100.
- `CHECK`: Requires the paid amount to be greater than zero.
- `UNIQUE (student_id, course_id)`: Prevents the same student from enrolling in the same course more than once.

---

## Dataset

After creating all three tables, insert the sample records below.

> **Important:** The tables use `GENERATED ALWAYS AS IDENTITY`, but the sample `INSERT` statements provide explicit IDs. PostgreSQL requires `OVERRIDING SYSTEM VALUE` when inserting manually supplied values into these identity columns.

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

Run the following queries to check the inserted records:

```sql
SELECT * FROM students;

SELECT * FROM courses;

SELECT * FROM enrollments;
```

## Expected Records

After successfully inserting the dataset, each table should contain the following number of records:

| Table | Expected Records |
|---|---:|
| `students` | 10 |
| `courses` | 8 |
| `enrollments` | 15 |
| **Total** | **33** |

## Important Notes

1. Create the `students` and `courses` tables before creating or inserting records into `enrollments`.
2. Insert data into `students` and `courses` before inserting data into `enrollments`. This is necessary because `enrollments` contains foreign keys referencing both tables.
3. The `NULL` phone and progress values are intentional sample data.
4. The `UNIQUE (student_id, course_id)` constraint means a student cannot have duplicate enrollment records for the same course.
5. The course ID column is named `course_id` in the table definition and must use that exact name in the `INSERT` statement.

---

**Database:** PostgreSQL  
**Project:** Online Course Enrollment Database
