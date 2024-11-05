CREATE TABLE Departments ( DeptID INT PRIMARY KEY, DeptName VARCHAR(50) );

CREATE TABLE Employees ( EmpID INT PRIMARY KEY, Name VARCHAR(50), DeptID INT, FOREIGN KEY (DeptID) REFERENCES Departments(DeptID) );

INSERT INTO Departments (DeptID, DeptName) VALUES (1, 'HR'), (2, 'Engineering'), (3, 'Marketing');

INSERT INTO Employees (EmpID, Name, DeptID) VALUES (1, 'Sai', 1), (2, 'Muthu', 2), (3, 'Nithesh', NULL), (4, 'Dev', 1); 

SELECT * FROM Employees; SELECT * FROM Departments;

![Screenshot 2024-11-04 201752](https://github.com/user-attachments/assets/fa858d14-dc39-46d4-8097-1bb61f21fbd4)


![Screenshot 2024-11-05 124313](https://github.com/user-attachments/assets/8dd5bb1f-f02d-49ea-b7ac-2e14cbbb9ebd)



![Screenshot 2024-11-05 124404](https://github.com/user-attachments/assets/8f82c4cd-69f0-4d91-a611-7af53299b94f)


INNER JOIN

SELECT Employees.Name AS Employee, Departments.DeptName AS Department FROM Employees INNER JOIN Departments ON Employees.DeptID = Departments.DeptID;

![image](https://github.com/user-attachments/assets/98e8c146-df9c-442e-acc1-45c6d124f079)


![image](https://github.com/user-attachments/assets/3fa93471-59b5-4ac9-9257-f4665a6516af)


LEFT JOIN

SELECT Employees.Name AS Employee, Departments.DeptName AS Department FROM Employees LEFT JOIN Departments ON Employees.DeptID = Departments.DeptID;

![image](https://github.com/user-attachments/assets/4c176c29-8e02-44af-bd07-ea666a509da7)

![image](https://github.com/user-attachments/assets/5ad23c17-c965-4936-b0a2-7bd91f6da5e5)

RIGHT JOIN

SELECT Employees.Name AS Employee, Departments.DeptName AS Department FROM Employees RIGHT JOIN Departments ON Employees.DeptID = Departments.DeptID;

![Screenshot 2024-11-04 201752](https://github.com/user-attachments/assets/84b373ac-8b29-4d44-ab1b-3c40f5646e89)


![Screenshot 2024-11-05 124914](https://github.com/user-attachments/assets/6cf4c987-5f31-4374-84a3-a969dd3f11c3)


EXPLANATION

INNER JOIN: Returns rows with matching values in both tables.
LEFT JOIN: Returns all rows from the left table, with matched rows from the right or NULL if no match.
RIGHT JOIN: Returns all rows from the right table, with matched rows from the left or NULL if no match.
FULL OUTER JOIN: Returns all rows from both tables, with NULL for unmatched rows in either table.


