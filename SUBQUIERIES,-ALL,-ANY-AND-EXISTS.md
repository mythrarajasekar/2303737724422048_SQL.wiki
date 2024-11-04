CREATE TABLE Clients (
    client_id INT,
    client_name VARCHAR(50),
    city VARCHAR(50)
);

INSERT INTO Clients (client_id, client_name, city) VALUES 
    (1, 'Sita', 'Los Angeles'), 
    (2, 'Rahul', 'Delhi'), 
    (3, 'Maria', 'Barcelona');

CREATE TABLE Orders (
    order_id INT,
    client_id INT,
    amount DECIMAL(10, 2)
);

INSERT INTO Orders (order_id, client_id, amount) VALUES 
    (1, 1, 1500.00), 
    (2, 1, 950.00), 
    (3, 2, 500.00), 
    (4, 3, 1200.00);

SELECT * FROM Clients; 
SELECT * FROM Orders;

![image](https://github.com/user-attachments/assets/a2086971-a98c-4345-9b38-b213a4cae08e)

## ALL

SELECT client_name 
FROM Clients 
WHERE client_id > ALL (SELECT client_id FROM Orders WHERE amount > 0);

![image](https://github.com/user-attachments/assets/3ac54e60-0a65-45c1-8d34-ca462bd674ee)

## ANY

SELECT client_name 
FROM Clients 
WHERE client_id = ANY (SELECT client_id FROM Orders);

![image](https://github.com/user-attachments/assets/25dcdcb9-7248-4348-b908-2030f57f5762)

## EXISTS

SELECT client_name 
FROM Clients c 
WHERE EXISTS (SELECT 1 FROM Orders o WHERE c.client_id = o.client_id);

![image](https://github.com/user-attachments/assets/c21963f5-20a7-45a4-80b8-6a1c59650afc)

## EXPLANATION

ALL: Requires a match with all values returned by the subquery. ANY: Requires a match with at least one value returned by the subquery. EXISTS: Checks for the existence of any records in the subquery that satisfy the condition.



















