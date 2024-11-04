CREATE TABLE home ( id INT, column1 VARCHAR(50), column2 VARCHAR(50), status VARCHAR(10) );

INSERT INTO home (id, column1, column2, status) VALUES (1, 'Prem', 'Berlin', 'active'), (2, 'Guru', 'Poland', 'inactive'), (3, 'Ezhil', 'Tokyo', 'active'); 

SELECT * FROM home;

![Screenshot 2024-11-04 195620](https://github.com/user-attachments/assets/a915a8c2-5318-4c89-bdb5-15b75c24f14e)


![Screenshot 2024-11-04 195357](https://github.com/user-attachments/assets/04e03c26-083f-458c-b28f-ab75b7bc3e57)


VIEW
CREATE VIEW active_home_view AS SELECT id, column1, column2 FROM home WHERE status = 'active'; SELECT * FROM active_home_view;

![image](https://github.com/user-attachments/assets/2593f72c-e323-4092-b909-88e07c69e1cf)

![image](https://github.com/user-attachments/assets/a5c1ba7e-0138-4a24-90bf-e0c5b9500288)

EXPLANATION
A view is a saved SQL query that presents data from one or more tables as a virtual table, allowing simplified access to specific data without storing it physically.use DROP to delete the view of the table.
