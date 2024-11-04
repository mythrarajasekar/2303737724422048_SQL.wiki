# CREATE TABLE

CREATE TABLE Employees ( emp_id INT PRIMARY KEY, emp_name VARCHAR(50), job_title VARCHAR(100), emp_salary DECIMAL(10, 2) );

INSERT INTO Employees (emp_id, emp_name, job_title, emp_salary) VALUES (1, 'Alice', 'Web Developer', 75000.00), (2, 'Bob', 'Data Scientist', 85000.00), (3, 'Charlie', 'Project Coordinator', 60000.00), (4, 'Diana', 'Graphic Designer', 50000.00), (5, 'Eve', 'Business Analyst', 70000.00);

SELECT * FROM Employees;

![image](https://github.com/user-attachments/assets/4dcf076a-32c3-47f0-a823-cc0a72c73473)

## WHERE

SELECT * FROM Employees WHERE emp_salary > 60000;

![image](https://github.com/user-attachments/assets/277158ec-220c-4834-887a-a136cd2c94e3)

## AND

SELECT * FROM Employees WHERE emp_salary > 60000 AND job_title LIKE '%Developer%';

![image](https://github.com/user-attachments/assets/cbd074c5-4bc2-445b-9de6-6b823e476b4f)


## OR
SELECT * FROM Employees WHERE emp_name = 'Alice' OR emp_name = 'Diana';

![image](https://github.com/user-attachments/assets/b52b0e89-44fa-48a3-a4dd-177695952753)

## IN

SELECT * FROM Employees WHERE job_title IN ('Web Developer', 'Data Scientist');

![image](https://github.com/user-attachments/assets/49761793-698a-429d-b079-c021e61fd4a9)

## NOT IN
SELECT * FROM Employees WHERE job_title NOT IN ('Graphic Designer', 'Project Coordinator');

![image](https://github.com/user-attachments/assets/075e9acc-02b3-4d31-881d-1ee80e9c9884)

## LIKE

SELECT * FROM Employees WHERE emp_name LIKE 'A%';

![image](https://github.com/user-attachments/assets/c729c1d9-0e6b-4d74-a705-3cd8810a706b)

## UPDATE

UPDATE Employees SET emp_salary = emp_salary * 1.10 WHERE emp_name = 'Eve'; SELECT * FROM Employees WHERE emp_name = 'Eve';

![image](https://github.com/user-attachments/assets/bf983339-4572-4f36-8f87-e9d83fd20b84)

## EXPLANATION

1.Table Creation: The Employees table is created with columns for ID, name, job title, and salary, with emp_id as the primary key.

2.Data Insertion: Five employee records are added, each with unique details.

3.Basic Querying: The SELECT * statement retrieves all employee records.

4.Filtering with WHERE: The WHERE clause filters records based on conditions, like salary thresholds.

5.AND/OR Conditions: AND combines multiple conditions, while OR retrieves records matching any specified condition.

6.IN and NOT IN: IN selects records matching any value from a list, and NOT IN excludes those records.

7.Pattern Matching and Updates: The LIKE operator performs pattern matching, and the UPDATE statement modifies existing records, such as adjusting salaries.




