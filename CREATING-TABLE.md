CREATE TABLE students (
    learner_id INT PRIMARY KEY,
    learner_name VARCHAR(50),
    average_score DECIMAL(3, 2)
);

INSERT INTO students (learner_id, learner_name, average_score) 
VALUES 
    (1, 'Vikram', 3.65),
    (2, 'Sanya', 3.80),
    (3, 'Neha', 3.55),
    (4, 'Ishaan', 3.90),
    (5, 'Tara', 3.75),
    (6, 'Ankit', 3.60),
    (7, 'Ritu', 3.85),
    (8, 'Rohan', 3.70);

SELECT * FROM students;

![image](https://github.com/user-attachments/assets/1c6efc99-5df8-43fe-9254-979fa03c0182)

## EXPLANATION

1.CREATE TABLE: Creates a table named students with columns id, name, and gpa. 2.INSERT INTO: Adds 8 rows of student data with their ID, name, and GPA. 3.SELECT * FROM students: Retrieves and displays all records from the students table.