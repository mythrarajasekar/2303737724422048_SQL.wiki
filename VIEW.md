CREATE TABLE Members (
    member_id INT,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    status VARCHAR(10)
);

INSERT INTO Members (member_id, first_name, last_name, status) VALUES 
    (1, 'Anika', 'Kumar', 'active'), 
    (2, 'Vikram', 'Singh', 'suspended'), 
    (3, 'Nisha', 'Rao', 'active');

SELECT * FROM Members;

![image](https://github.com/user-attachments/assets/3ecc1d5c-5ad8-4314-85df-e8cc8e17a708)

## VIEW

CREATE VIEW ActiveUsers AS 
SELECT user_id, first_name, last_name 
FROM Users 
WHERE account_status = 'active';

SELECT * FROM ActiveUsers;

![image](https://github.com/user-attachments/assets/c5b4cf34-1eb8-4805-a7c9-b6985aef4c39)

## EXPLANATION

A view is a saved SQL query that presents data from one or more tables as a virtual table, allowing simplified access to specific data without storing it physically.use DROP to delete the view of the table.

