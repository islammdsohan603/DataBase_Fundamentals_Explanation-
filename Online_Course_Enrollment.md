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

