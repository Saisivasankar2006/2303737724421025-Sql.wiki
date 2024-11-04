CREATE TABLE departments ( dept_id INT PRIMARY KEY, dept_name VARCHAR(50) );

INSERT INTO departments (dept_id, dept_name) VALUES (1, ' Civil'), (2, 'Environmental'), (3, 'Geo '), (4, 'Finance'), (5, 'Agricultural '), (6, 'Civil'); select * from departments;


![Screenshot 2024-11-04 201752](https://github.com/user-attachments/assets/b88e67c7-007a-4b74-a77c-2e8a243c3a35)


![Screenshot 2024-11-04 201113](https://github.com/user-attachments/assets/abfd0341-9bbc-4553-a659-20156968fe25)

DISTINCT

SELECT DISTINCT dept_name FROM department;


![Screenshot 2024-11-04 201752](https://github.com/user-attachments/assets/c45541bf-deed-4abf-acb7-da71ec4a1561)


![Screenshot 2024-11-04 201310](https://github.com/user-attachments/assets/3c2e6483-6ebc-48e4-8a01-b2cc0e76235f)


ORDER BY

SELECT * FROM departments ORDER BY dept_name ASC;


![Screenshot 2024-11-04 201752](https://github.com/user-attachments/assets/179e5fae-641c-4172-a46e-f1856c9b5f6b)


![Screenshot 2024-11-04 201545](https://github.com/user-attachments/assets/1ed8dcb5-9142-4f0b-91a2-498b4fcb8a00)


EXPLANATION


DISTINCT removes duplicate rows from the result set, while ORDER BY arranges the rows in ascending or descending order based on specified columns.



