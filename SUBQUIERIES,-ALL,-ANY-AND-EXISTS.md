CREATE TABLE home ( id INT, name VARCHAR(50), city VARCHAR(50) );

CREATE TABLE orders ( order_id INT, home_id INT, amount DECIMAL(10, 2) ); INSERT INTO home (id, name, city) VALUES (1, 'Shan', 'Tokyo'), (2, 'Sharvesh', 'Chennai'), (3, 'Pradeep', 'Newyork');

INSERT INTO orders (order_id, home_id, amount) VALUES (1, 1, 500), (2, 1, 1500), (3, 2, 200), (4, 3, 800);


ALL

SELECT name FROM home WHERE id = ALL (SELECT home_id FROM orders WHERE amount > 100);



![image](https://github.com/user-attachments/assets/f333c646-458f-499d-a43f-c3562ace4e24)

ANY

SELECT name FROM home WHERE id = ANY (SELECT home_id FROM orders WHERE amount > 1000);

![image](https://github.com/user-attachments/assets/bb57033b-116d-47b5-9942-247c273d98cd)

EXISTS

SELECT name FROM home WHERE EXISTS (SELECT 1 FROM orders WHERE home.id = orders.home_id);

![image](https://github.com/user-attachments/assets/f56474b4-02ac-42b0-8c0e-8022bd0fe14f)

EXPLANATION

ALL: Requires a match with all values returned by the subquery. ANY: Requires a match with at least one value returned by the subquery. EXISTS: Checks for the existence of any records in the subquery that satisfy the condition.
