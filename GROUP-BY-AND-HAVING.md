CREATE TABLE SalesData ( sale_id INT PRIMARY KEY, product_name VARCHAR(100), sale_amount DECIMAL(10, 2), sale_date DATE ); INSERT INTO SalesData (sale_id, product_name, sale_amount, sale_date) VALUES (1, 'Airpods', 1500.00, '2024-11-10'), (2, 'Airpods', 1400.00, '2024-11-12'), (3, 'Monitor', 800.00, '2024-09-13'), (4, 'Monitor', 750.00, '2024-08-15'), (5, 'Tablet', 300.00, '2024-07-15'); SELECT * FROM SalesData; 
![image](https://github.com/user-attachments/assets/bbf2e2f6-b404-4c91-89bb-4235dabe4c4e)

GROUP BY
CREATE TABLE SalesData ( sale_id INT PRIMARY KEY, product_name VARCHAR(100), sale_amount DECIMAL(10, 2), sale_date DATE ); INSERT INTO SalesData (sale_id, product_name, sale_amount, sale_date) VALUES (1, 'Airpods', 1500.00, '2024-11-10'), (2, 'Airpods', 1400.00, '2024-11-12'), (3, 'Monitor', 800.00, '2024-09-13'), (4, 'Monitor', 750.00, '2024-08-15'), (5, 'Tablet', 300.00, '2024-07-15'); SELECT product_name, COUNT(*) AS total_sales FROM SalesData GROUP BY product_name; 
![image](https://github.com/user-attachments/assets/6d0a6954-b8d5-42c7-b37a-03b59f0b0f87)
HAVING
CREATE TABLE SalesData ( sale_id INT PRIMARY KEY, product_name VARCHAR(100), sale_amount DECIMAL(10, 2), sale_date DATE ); INSERT INTO SalesData (sale_id, product_name, sale_amount, sale_date) VALUES (1, 'Airpods', 1500.00, '2024-11-10'), (2, 'Airpods', 1400.00, '2024-11-12'), (3, 'Monitor', 800.00, '2024-09-13'), (4, 'Monitor', 750.00, '2024-08-15'), (5, 'Tablet', 300.00, '2024-07-15'); SELECT product_name, SUM(sale_amount) AS total_amount FROM SalesData GROUP BY product_name HAVING SUM(sale_amount) > 1000; 
![image](https://github.com/user-attachments/assets/5ebfe8bb-0a71-41f6-9f60-47af4917fba5)
![image](https://github.com/user-attachments/assets/89fc7345-ed24-45e4-a526-5188fb839018)
EXPLANATION
GROUP BY organizes rows into groups based on a column, while HAVING filters those groups based on an aggregate condition.

