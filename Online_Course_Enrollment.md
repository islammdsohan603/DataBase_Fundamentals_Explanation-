 ## Online Course Enrollment


 ## DataBase Desgin 


 ![alt text](image-2.png)
  
  -- TABLE 1: Students


CREATE TABLE students (
    student_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    first_name varchar(50),
    last_name varchar(50),
    email varchar(100) NOT NULL UNIQUE,
    phone varchar(20),
    country varchar(50),
    enrollment_date DATE
);

-- TABLE 2: Courses



CREATE TABLE courses (
    course_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    course_title varchar(150),
    category varchar(50),
    price decimal(10, 2) CHECK (price > 0),
    instructor varchar(100),
    published_year INTEGER
);


-- TABLE 3: Enrollments

CREATE TABLE enrollments (
    enrollment_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    student_id INTEGER NOT NULL
        REFERENCES students(student_id),

    course_id INTEGER NOT NULL
        REFERENCES courses(course_id),

    enrollment_date DATE,

    progress_percentage INTEGER
        CHECK (progress_percentage BETWEEN 0 AND 100),

    paid_amount DECIMAL(10,2)
        CHECK (paid_amount > 0),

    UNIQUE (student_id, course_id)
);
 

## DATASET TO INSERT

# Instruction
After creating your tables, insert the following data. You'll need to write INSERT statements for each table.

1. Insert Students (10 Records)

INSERT INTO students (
    student_id,
    first_name,
    last_name,
    email,
    phone,
    country,
    enrollment_date
)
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

2. Insert Courses (8 Records)

তোমার আগের CREATE TABLE অনুযায়ী এখানে courses_id ব্যবহার করেছি।

INSERT INTO courses (
    courses_id,
    course_title,
    category,
    price,
    instructor,
    published_year
)
VALUES
(1, 'Complete SQL Bootcamp', 'Database', 49.99, 'John Carter', 2021),
(2, 'Advanced JavaScript', 'Programming', 59.99, 'Sarah Miller', 2020),
(3, 'Python for Data Science', 'Data Science', 69.99, 'David Kim', 2022),
(4, 'Web Development with React', 'Programming', 54.99, 'Emily Stone', 2021),
(5, 'Machine Learning Basics', 'AI', 79.99, 'Andrew Ng', 2019),
(6, 'Cloud Computing Fundamentals', 'Cloud', 64.99, 'James Allen', 2020),
(7, 'UI/UX Design Essentials', 'Design', 39.99, 'Laura Scott', 2022),
(8, 'DevOps for Beginners', 'DevOps', 74.99, 'Michael Brown', 2023);

3. Insert Enrollments (15 Records)

INSERT INTO enrollments (
    enrollment_id,
    student_id,
    course_id,
    enrollment_date,
    progress_percentage,
    paid_amount
)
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

4. Verify Data
SELECT * FROM students;

SELECT * FROM courses;

SELECT * FROM enrollments;


Expected Records
Table	Total Records
students	10
courses	8
enrollments	15


মনে রেখো: তোমার enrollments টেবিলের Foreign Key-গুলো সঠিকভাবে কাজ করছে কি না, সেটি নিশ্চিত করতে আগে students এবং courses-এ ডেটা Insert করতে হবে। তারপর enrollments-এ Insert করবে।