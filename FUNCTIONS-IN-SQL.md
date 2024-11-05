CREATE TABLE college ( student_id INT PRIMARY KEY, student_name VARCHAR(50), department VARCHAR(50), age INT, marks INT ); INSERT INTO college (student_id, student_name, department, age, marks) VALUES (1, 'Shan', 'IT', 18, 95), (2, 'Pradeep', 'CSBS', 18, 92), (3, 'Sai', 'ECE', 18, 86), (4, 'Prem', 'Civil', 18, 95), (5, 'Kumar', 'AGRI', 18, 95);

select * from college;

![Screenshot 2024-11-04 201752](https://github.com/user-attachments/assets/8569862d-6247-498c-aee7-a921a7cd3349)

![image](https://github.com/user-attachments/assets/c5c347ef-c7d9-4f1c-9f96-0dd529ee808b)

AGGREGATE FUNCTION

COUNT

SELECT COUNT(*) AS student_count FROM college;


![image](https://github.com/user-attachments/assets/db8299ad-9254-4ded-bb74-10ccb73fe6ab)

![image](https://github.com/user-attachments/assets/c65236f4-5903-4375-bc33-150a42a68eb9)

SUM

SELECT SUM(marks) AS total_marks FROM college;

![image](https://github.com/user-attachments/assets/b7a329cf-15c7-46ff-9bfe-ed42bf4e5dcf)

![image](https://github.com/user-attachments/assets/08b85fb7-644c-4a5e-93fd-9b566ee5a862)

AVG

SELECT AVG(marks) AS average_marks FROM college;

![image](https://github.com/user-attachments/assets/0ead3aeb-bc37-4786-bf12-7676cd6e20f4)

![image](https://github.com/user-attachments/assets/ce095fad-0c0c-43a0-9e3c-37a1fc4f3af3)

MAX AND MIN

SELECT MAX(marks) AS highest_marks, MIN(marks) AS lowest_marks FROM college;

![image](https://github.com/user-attachments/assets/bdcac8b4-8af9-4187-8921-4f40673203aa)

![image](https://github.com/user-attachments/assets/8823cf47-0a5a-4431-b02b-e09a1168c5c6)

STRING FUNCTIONS

UPPER

SELECT UPPER(student_name) AS name_upper FROM college;

![image](https://github.com/user-attachments/assets/0f831a83-5bd2-482a-82c3-9f4c619702d4)

![image](https://github.com/user-attachments/assets/f0ec7f89-48a2-4763-95fe-1a6bec878fb5)

CONCAT

SELECT student_name || ' - ' || department AS name_department FROM college;

![image](https://github.com/user-attachments/assets/ddb01f85-2fbe-4217-9669-c6448bdba882)

![image](https://github.com/user-attachments/assets/3732ae21-2909-438f-abb8-7b44f555ce1c)

EXPLANATION

COUNT(): Returns the total number of rows that match a condition.
SUM(): Calculates the total sum of a numeric column.
AVG(): Computes the average value of a numeric column.
MAX(): Finds the highest value in a column.
MIN(): Finds the lowest value in a column.
UPPER(): Converts a string to uppercase.
CONCAT(): Joins two or more strings into a single string (use || for SQLite).






