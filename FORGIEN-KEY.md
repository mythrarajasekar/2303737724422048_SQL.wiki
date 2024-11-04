CREATE TABLE divisions (
    dept_id INT PRIMARY KEY,
    dept_name VARCHAR(50) NOT NULL,
    established_date DATE,
    location VARCHAR(50)
);

CREATE TABLE staff (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(30) NOT NULL,
    role VARCHAR(20) DEFAULT 'unassigned',
    dept_id INT,
    FOREIGN KEY (dept_id) REFERENCES divisions(dept_id)
);

INSERT INTO divisions (dept_id, dept_name, established_date, location) 
VALUES 
    (1, 'Sales', '2019-02-10', 'Chicago'),
    (2, 'Customer Support', '2020-05-20', 'San Francisco');

INSERT INTO staff (emp_id, emp_name, role, dept_id) 
VALUES 
    (1, 'David', 'Sales Executive', 1),
    (2, 'Eva', 'Support Specialist', 2),
    (3, 'Frank', 'Sales Analyst', 1);

SELECT * FROM divisions;

SELECT * FROM staff;

![image](https://github.com/user-attachments/assets/7358f418-41b7-4b8f-9212-69dee760751e)

## EXPLANATION

A foreign key is a field (or collection of fields) in one table that uniquely identifies a row of another table, establishing a link between the two tables to maintain referential integrity in the database.