Constraints in SQL are rules applied to table columns to ensure data accuracy, consistency, and integrity.

CREATE TABLE emp ( emp_id INT PRIMARY KEY , ename VARCHAR(30) NOT NULL, job_desc VARCHAR(20) DEFAULT 'unassigned', salary INT, pan VARCHAR(10) UNIQUE ); 

INSERT INTO emp (emp_id,ename, job_desc, salary, pan) VALUES (1,'Prem', 'Systems Administrator', 400000, 'ABCDE1234F'), (2,'Shan', 'Network Administrator', 100000, 'FGHIJ5678K'), (3,'Sai', 'Business Intelligence Analyst', 120000, 'KLMNO9876P'); 

SELECT * FROM emp; 

![Screenshot 2024-11-04 201752](https://github.com/user-attachments/assets/f6209431-5a52-4f25-a3f4-d558afff0c7a)


![Screenshot 2024-11-04 194240](https://github.com/user-attachments/assets/6eb343bc-1233-46bb-ac37-ee26d5969a47)

ERRORS

CREATE TABLE emp ( emp_id INT PRIMARY KEY , ename VARCHAR(30) NOT NULL, job_desc VARCHAR(20) DEFAULT 'unassigned', salary INT, pan VARCHAR(10) UNIQUE );

INSERT INTO emp (emp_id,ename, job_desc, salary, pan) VALUES (1,'Prem', 'Systems Administrator', 400000, 'ABCDE1234F'), (2,'Shan', 'Network Administrator', 100000, 'FGHIJ5678K'), (3,'Sai', 'Business Intelligence Analyst', 120000, 'KLMNO9876P'); 

SELECT * FROM em;


![image](https://github.com/user-attachments/assets/e5e23361-7555-4bbb-814e-727edbf52120)
 



EXPLANATION
1. PRIMARY KEY: Uniquely identifies each record in a table and cannot contain null values.
2. NOT NULL: Ensures that a column cannot have a null value, requiring data entry for that column.
3. DEFAULT: Specifies a default value for a column when no value is provided during record insertion.
4. UNIQUE: Ensures all values in a column are distinct, preventing duplicate entries.