CREATE TABLE employes ( id INT PRIMARY KEY, name VARCHAR(50), jobdesp VARCHAR(100), salary DECIMAL(10, 2) );

INSERT INTO employes (id, name, varun, salary) VALUES (1,'dhanush', 'Software Engineer', 70000.00), (2, 'Mani', 'Data Analyst', 65000.00), (3, 'tharun', 'HR Manager', 60000.00), (4, 'Dharshan', 'Marketing Specialist', 55000.00), (5, 'Arun', 'Product Manager', 80000.00); select * from employes;

![Screenshot 2024-11-04 201752](https://github.com/user-attachments/assets/34310674-0404-47b7-a767-aa21a1debb51)


![Screenshot 2024-11-05 142854](https://github.com/user-attachments/assets/41e58e3e-197c-42e5-bee4-e127e2014f92)

WHERE

SELECT * FROM employes WHERE salary > 60000;

![image](https://github.com/user-attachments/assets/21981f3b-fc68-4ed1-9c28-828bd68a9bc0)


![Screenshot 2024-11-05 143023](https://github.com/user-attachments/assets/1e7acfad-bd2a-4b81-adf7-7dcc520a8287)

AND

SELECT * FROM employes WHERE jobdesp = 'Software Engineer' AND salary > 65000;

![image](https://github.com/user-attachments/assets/637df264-b6b8-4741-b0fc-4c3e355fee4e)


![Screenshot 2024-11-05 143143](https://github.com/user-attachments/assets/1e4571a3-414e-41b0-b6e1-38ba029ec193)

OR

SELECT * FROM employees WHERE jobdesp = 'Data Analyst' OR jobdesp = 'HR Manager';

![image](https://github.com/user-attachments/assets/941714a4-771d-431c-91a0-7533e0b7b6a8)

![Screenshot 2024-11-05 143237](https://github.com/user-attachments/assets/99fdf486-f974-40ff-bd0a-897f767ca1b4)

IN

SELECT * FROM employees WHERE name IN ('Dhanush', 'Mani', 'Dharshan');

![image](https://github.com/user-attachments/assets/b9075803-efaf-41bc-a3ff-a734975dad9b)

![Screenshot 2024-11-05 143502](https://github.com/user-attachments/assets/87111712-a83c-4064-9477-e586816d0efd)

NOT IN

SELECT * FROM employees WHERE jobdesp NOT IN ('Product Manager', 'HR Manager');

![image](https://github.com/user-attachments/assets/cc40cfe8-a756-418a-96b2-6318a18feddc)

![Screenshot 2024-11-05 143640](https://github.com/user-attachments/assets/3226422c-a7f8-4fc3-b20e-c2badaebf0e2)

LIKE

SELECT * FROM employees WHERE name LIKE 'D%';

![image](https://github.com/user-attachments/assets/cc40cfe8-a756-418a-96b2-6318a18feddc)

![Screenshot 2024-11-05 143756](https://github.com/user-attachments/assets/34761e45-45dc-48bb-a277-7c8a1cc2e966)

UPDATE

UPDATE employes SET salary = 75000.00 WHERE name = 'Dev';

![image](https://github.com/user-attachments/assets/cc40cfe8-a756-418a-96b2-6318a18feddc)

![Screenshot 2024-11-05 143908](https://github.com/user-attachments/assets/4d01c1c9-6652-4df0-b710-26b2e1bd983d)

EXPLANATION

WHERE Clause: Retrieves employees with a salary greater than 60,000.

AND Clause: Retrieves employees who are Software Engineers and earn more than 65,000.

OR Clause: Retrieves employees who are either Data Analysts or HR Managers.

IN Clause: Retrieves employees whose names are Dhanush, Mani, or Dharshan.

NOT IN Clause: Retrieves employees whose job description is not Product Manager or HR Manager.

LIKE Clause: Retrieves employees whose names start with the letter 'D'.

** UPDATE Clause:** Updates the salary of the employee 'Dhanush' to 75,000







