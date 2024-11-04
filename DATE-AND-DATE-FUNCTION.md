CREATE TABLE Studentattendance ( student_id INT PRIMARY KEY, student_name VARCHAR(100), attendance_date DATE DEFAULT CURRENT_DATE, status VARCHAR(10) ); INSERT INTO Studentattendance (student_id, student_name, status) VALUES (1, 'Ravi', 'Present'); select * from Studentattendance;


![image](https://github.com/user-attachments/assets/456eef23-db1c-4dd0-b70c-01c16ccac83b)


![image](https://github.com/user-attachments/assets/508b2b5e-e1cf-43fe-b502-463f300f63d9)


EXPLANATION

1.DATE is used for date values (year, month, day). 2. The function used is CURRENT_DATE.
