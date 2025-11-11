## 🧠 Basic SQL Practice Queries

This file contains beginner-friendly SQL commands covering all CRUD operations, `GROUP BY`, `HAVING`, `LIMIT`, `OFFSET`, and `JOIN` examples — created by **Bhaskar Ayush Saha**.

---

```sql
-- =========================================
-- 📘 Basic SQL Practice Queries for Beginners
-- Author: Bhaskar Ayush Saha
-- Description: Covers SQL fundamentals — CREATE, INSERT, SELECT, UPDATE, DELETE,
-- GROUP BY, HAVING, LIMIT, OFFSET, and JOIN queries.
-- =========================================


-- =====================================================
-- Question 1: Create a table named 'students' with columns:
-- id (INT, Primary Key), name (VARCHAR), age (INT), grade (VARCHAR)
-- =====================================================
CREATE TABLE students (
  id INT PRIMARY KEY,
  name VARCHAR(50),
  age INT,
  grade VARCHAR(10)
);


-- =====================================================
-- Question 2: Insert 5 sample records into the 'students' table.
-- =====================================================
INSERT INTO students (id, name, age, grade) VALUES
(1, 'Riya Sharma', 20, 'A'),
(2, 'Amit Kumar', 22, 'B'),
(3, 'Sneha Verma', 21, 'A'),
(4, 'Rohit Das', 23, 'C'),
(5, 'Priya Singh', 20, 'B');


-- =====================================================
-- Question 3: Retrieve all data from the 'students' table.
-- =====================================================
SELECT * FROM students;


-- =====================================================
-- Question 4: Retrieve the names of students who scored grade 'A'.
-- =====================================================
SELECT name FROM students
WHERE grade = 'A';


-- =====================================================
-- Question 5: Find the total number of students in the table.
-- =====================================================
SELECT COUNT(*) AS total_students
FROM students;


-- =====================================================
-- Question 6: Retrieve all students older than 21.
-- =====================================================
SELECT * FROM students
WHERE age > 21;


-- =====================================================
-- Question 7: Update 'Rohit Das' grade from 'C' to 'B'.
-- =====================================================
UPDATE students
SET grade = 'B'
WHERE name = 'Rohit Das';


-- =====================================================
-- Question 8: Delete the record of student named 'Priya Singh'.
-- =====================================================
DELETE FROM students
WHERE name = 'Priya Singh';


-- =====================================================
-- Question 9: Retrieve students sorted by their age (ascending).
-- =====================================================
SELECT * FROM students
ORDER BY age ASC;


-- =====================================================
-- Question 10: Count how many students are in each grade.
-- =====================================================
SELECT grade, COUNT(*) AS total_students
FROM students
GROUP BY grade;


-- =====================================================
-- Question 11: Create another table 'courses' with columns:
-- course_id (INT, Primary Key), course_name (VARCHAR)
-- =====================================================
CREATE TABLE courses (
  course_id INT PRIMARY KEY,
  course_name VARCHAR(50)
);


-- =====================================================
-- Question 12: Insert sample courses into the 'courses' table.
-- =====================================================
INSERT INTO courses (course_id, course_name) VALUES
(101, 'Database Systems'),
(102, 'Web Development'),
(103, 'Data Structures');


-- =====================================================
-- Question 13: Create a 'student_courses' table to show which student took which course.
-- =====================================================
CREATE TABLE student_courses (
  student_id INT,
  course_id INT,
  FOREIGN KEY (student_id) REFERENCES students(id),
  FOREIGN KEY (course_id) REFERENCES courses(course_id)
);


-- =====================================================
-- Question 14: Insert few sample enrollments into 'student_courses'.
-- =====================================================
INSERT INTO student_courses (student_id, course_id) VALUES
(1, 101),
(1, 102),
(2, 103),
(3, 101),
(4, 102);


-- =====================================================
-- Question 15: Retrieve all students with their enrolled course names (JOIN example).
-- =====================================================
SELECT s.name AS student_name, c.course_name
FROM students s
JOIN student_courses sc ON s.id = sc.student_id
JOIN courses c ON sc.course_id = c.course_id;


-- =====================================================
-- Question 16: Retrieve all students who have not enrolled in any course. (LEFT JOIN)
-- =====================================================
SELECT s.name
FROM students s
LEFT JOIN student_courses sc ON s.id = sc.student_id
WHERE sc.course_id IS NULL;


-- =====================================================
-- Question 17: Retrieve only those grades that have more than 1 student. (HAVING)
-- =====================================================
SELECT grade, COUNT(*) AS total_students
FROM students
GROUP BY grade
HAVING COUNT(*) > 1;


-- =====================================================
-- Question 18: Retrieve the first 3 students based on ascending order of age. (LIMIT)
-- =====================================================
SELECT * FROM students
ORDER BY age ASC
LIMIT 3;


-- =====================================================
-- Question 19: Retrieve the next 2 students after skipping the first 2 results. (OFFSET)
-- =====================================================
SELECT * FROM students
ORDER BY age ASC
LIMIT 2 OFFSET 2;


-- =====================================================
-- Question 20: Retrieve the number of courses each student is enrolled in.
-- Show only those enrolled in more than 1 course. (GROUP BY + HAVING)
-- =====================================================
SELECT s.name AS student_name, COUNT(sc.course_id) AS total_courses
FROM students s
JOIN student_courses sc ON s.id = sc.student_id
GROUP BY s.name
HAVING COUNT(sc.course_id) > 1;

-- =========================================
-- ✅ END OF FILE
-- =========================================
