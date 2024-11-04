CREATE TABLE Sales (
    order_id INT PRIMARY KEY,
    item_name VARCHAR(100),
    order_amount DECIMAL(10, 2),
    order_date DATE
);

INSERT INTO Sales (order_id, item_name, order_amount, order_date) 
VALUES 
    (1, 'Laptop', 1500.00, '2024-10-01'),
    (2, 'Headphones', 75.00, '2024-10-02'),
    (3, 'Webcam', 60.00, '2024-10-03'),
    (4, 'Microphone', 80.00, '2024-10-04'),
    (5, 'Desk Chair', 300.00, '2024-10-05');

SELECT * FROM Sales;

![image](https://github.com/user-attachments/assets/7fef0546-0860-4d67-b542-1810b9c0716d)

## GROUP BY

SELECT item_name, SUM(order_amount) AS total_sales 
FROM Sales 
GROUP BY item_name;

![image](https://github.com/user-attachments/assets/e62320d3-c0a2-40e3-b47b-2e2aa5761652)

## HAVING
SELECT item_name, SUM(order_amount) AS total_sales 
FROM Sales 
GROUP BY item_name 
HAVING SUM(order_amount) > 200;

![image](https://github.com/user-attachments/assets/406ebb27-fc4b-4921-8c63-9e5beb99ddcb)

## EXPLANATION
GROUP BY organizes rows into groups based on a column, while HAVING filters those groups based on an aggregate condition.
