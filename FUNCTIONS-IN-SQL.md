CREATE TABLE college (
    student_id INT PRIMARY KEY,
    student_name VARCHAR(50),
    major VARCHAR(50),
    age INT,
    gpa DECIMAL(3, 2)
);

INSERT INTO college (student_id, student_name, major, age, gpa) 
VALUES 
    (1, 'Sita', 'Computer Science', 23, 3.4),
    (2, 'Raj', 'Engineering', 24, 3.6),
    (3, 'Anjali', 'Psychology', 22, 3.8),
    (4, 'Vikram', 'Mathematics', 21, 3.7),
    (5, 'Deepa', 'History', 20, 3.9);

SELECT * FROM college;

![image](https://github.com/user-attachments/assets/afbe7a37-b972-49b0-8085-bcabf1593ba9)

# AGGREGATE FUNCTION

## COUNT

SELECT COUNT(*) AS total_students FROM college;

![image](https://github.com/user-attachments/assets/e41be62c-b4ad-4758-94f8-f925e2fda3e4)

## SUM

SELECT AVG(gpa) AS average_gpa FROM college;

![image](https://github.com/user-attachments/assets/4af66500-2bc3-4cf2-a3a4-9bb18ba09a70)

## AVG

SELECT AVG(gpa) AS average_gpa FROM college;

![image](https://github.com/user-attachments/assets/29a48f43-3366-4372-be56-c162468d82eb)

## MAX AND MIN

SELECT 
    MAX(gpa) AS max_gpa, 
    MIN(gpa) AS min_gpa 
FROM college;

![image](https://github.com/user-attachments/assets/c9abd06f-e652-42c7-9f54-d43bda3981cf)

# STRING FUNCTIONS

## UPPER

SELECT 
    student_id, 
    UPPER(student_name) AS student_name_upper, 
    major, 
    age, 
    gpa 
FROM college;

![image](https://github.com/user-attachments/assets/4123a7b1-08f6-4409-9bda-67a7283a940d)

## CONCAT

SELECT 
    student_id, 
    CONCAT(student_name, ' - ', major) AS student_major, 
    age, 
    gpa 
FROM college;

![image](https://github.com/user-attachments/assets/bdce9edc-b9b1-4728-bcbc-7694ee8f1af7)

# EXPLANATION

1.COUNT(): Returns the total number of rows that match a condition.

2.SUM(): Calculates the total sum of a numeric column.

3.AVG(): Computes the average value of a numeric column.

4.MAX(): Finds the highest value in a column.

5.MIN(): Finds the lowest value in a column.

6.UPPER(): Converts a string to uppercase.

7.CONCAT(): Joins two or more strings into a single string (use || for SQLite).