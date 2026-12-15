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
 