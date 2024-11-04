CREATE TABLE project ( project_id INT PRIMARY KEY , project_name VARCHAR(50) NOT NULL, start_date DATE, end_date DATE );

CREATE TABLE EMP ( emp_id INT PRIMARY KEY , emp_name VARCHAR(30) NOT NULL, job_title VARCHAR(20) DEFAULT 'unassigned', project_id INT, FOREIGN KEY (project_id) REFERENCES project(project_id) );

INSERT INTO project (project_id,project_name, start_date, end_date) VALUES (1,'App devop', '2024-01-01', '2024-06-30'), (2,'Hotel management', '2024-03-15', '2024-09-15'); 

INSERT INTO ab (emp_id,emp_name, job_title, project_id) VALUES (1,'Mogesh', 'Developer', 1), (2,'Dhiranesh', 'Manager', 2); 

SELECT * FROM project;

SELECT * FROM EMP;

![image](https://github.com/user-attachments/assets/f5ed3392-78f3-4522-9026-66f6ab5270f6)


![Screenshot 2024-11-04 193403](https://github.com/user-attachments/assets/e457b209-3d72-416e-96d9-f91fadbecc61)



![Screenshot 2024-11-04 193419](https://github.com/user-attachments/assets/d3678532-e5d6-4be5-9896-f8f5dfb95894)

EXPLANATION
A foreign key is a field (or collection of fields) in one table that uniquely identifies a row of another table, establishing a link between the two tables to maintain referential integrity in the database.In your code, the foreign key is used in the EMP table to create a relationship with the project table.
