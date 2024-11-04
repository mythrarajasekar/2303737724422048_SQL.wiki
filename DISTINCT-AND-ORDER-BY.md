CREATE TABLE Divisions (
    dept_id INT PRIMARY KEY,
    dept_name VARCHAR(50)
);
INSERT INTO Divisions (dept_id, dept_name) 
VALUES 
    (1, 'Operations'),
    (2, 'Sales'),
    (3, 'Research'),
    (4, 'Customer Service'),
    (5, 'Legal'),
    (6, 'Product Development');

SELECT * FROM Divisions;

![image](https://github.com/user-attachments/assets/ab64959e-2eda-4a77-8b16-47bef3304a70)

## DISTINCT

SELECT DISTINCT dept_name FROM Divisions;

![image](https://github.com/user-attachments/assets/71747753-4503-4ae7-91e4-b92bf6bc73dd)

## ORDER BY

SELECT * FROM Divisions ORDER BY dept_name ASC;

![image](https://github.com/user-attachments/assets/e263c8cd-353a-401e-8618-1c2dd0c8d7b9)

## EXPLANATION
DISTINCT removes duplicate rows from the result set, while ORDER BY arranges the rows in ascending or descending order based on specified columns.
