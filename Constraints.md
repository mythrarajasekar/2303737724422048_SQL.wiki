CREATE TABLE staff (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(30) NOT NULL,
    position VARCHAR(20) DEFAULT 'unassigned',
    salary INT,
    tax_id VARCHAR(10) UNIQUE
);

INSERT INTO staff (employee_id, employee_name, position, salary, tax_id) 
VALUES 
    (1, 'Arjun', 'Manager', 120000, 'ABC12345X'),
    (2, 'Nina', 'Team Lead', 115000, 'DEF67890Y'),
    (3, 'Rohit', 'Developer', 95000, 'GHI12345Z');

SELECT * FROM staff;

![image](https://github.com/user-attachments/assets/b18fb294-0c9e-468f-bd1b-d0f768ce9bc8)

## EXPLANATION

1.PRIMARY KEY: Uniquely identifies each record in a table and cannot contain null values. 
2.NOT NULL: Ensures that a column cannot have a null value, requiring data entry for that column. 
3.DEFAULT: Specifies a default value for a column when no value is provided during record insertion. 
4.UNIQUE: Ensures all values in a column are distinct, preventing duplicate entries.