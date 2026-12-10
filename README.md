# Experiment-5-Implementation-SQL-for-DDL-DML-Commands-

## Aim
To write and execute SQL commands to implement DDL (Data Definition Language) and DML (Data Manipulation Language) operations on a database, including creating tables, inserting, retrieving, updating, deleting, and querying data.

## Algorithm

### DDL Commands
1. Start the program.
2. Create a database named `COLLEGE`.
3. Select the database using the `USE` command.
4. Create the `DEPARTMENT` table with primary key, unique, and not-null constraints.
5. Create the `STUDENT` table with primary key, foreign key, check, unique, and default constraints.
6. Add a `Phone` column using `ALTER TABLE`.
7. Add a check constraint to validate the phone number length.
8. Add a check constraint to ensure the student name is not empty.
9. Display table structures using `DESCRIBE`.
10. Rename the `STUDENT` table to `STUDENT_DETAILS`.
11. Remove the `Phone` column using `DROP COLUMN`.
12. Create the `COURSE` table with appropriate constraints.
13. Remove all records from `COURSE` using `TRUNCATE`.
14. Permanently remove the `COURSE` table using `DROP TABLE`.
15. Stop the program.

### DML Commands
1. Start the program.
2. Create a database named `HOSPITAL`.
3. Select the database using the `USE` command.
4. Create the `PATIENT` table.
5. Insert patient records using `INSERT`.
6. Display all patient records using `SELECT`.
7. Retrieve patients whose age is greater than 40 using `WHERE`.
8. Retrieve patients suffering from Diabetes.
9. Increase all patients' fees by 500 using `UPDATE`.
10. Update Anu's disease from Asthma to Allergy.
11. Delete patients whose fees are less than 3000.
12. Display patient records in descending order of fees using `ORDER BY`.
13. Calculate average patient fees using `AVG()`.
14. Find the highest patient fees using `MAX()`.
15. Stop the program.

## Procedure
1. Open MySQL Workbench or any SQL environment.
2. Create a new SQL query.
3. Type or paste the SQL commands.
4. Execute the DDL commands to create and modify databases and tables.
5. Execute the DML commands to insert patient records.
6. Use `SELECT` commands to retrieve and filter records.
7. Use `UPDATE` commands to modify existing records.
8. Use `DELETE` commands to remove records.
9. Execute aggregate and sorting queries.
10. Observe the database structure and output.

## Program

### Part A: DDL Commands

```sql
CREATE DATABASE COLLEGE;

USE COLLEGE;

CREATE TABLE DEPARTMENT (
    Dept_ID INT PRIMARY KEY,
    Dept_Name VARCHAR(30) NOT NULL UNIQUE,
    Location VARCHAR(30)
);

CREATE TABLE STUDENT (
    Student_ID INT PRIMARY KEY,
    Student_Name VARCHAR(50) NOT NULL,
    Email VARCHAR(50) UNIQUE,
    Age INT CHECK (Age >= 17),
    Dept_ID INT,
    Status VARCHAR(10) DEFAULT 'Active',
    FOREIGN KEY (Dept_ID) REFERENCES DEPARTMENT(Dept_ID)
);

ALTER TABLE STUDENT
ADD Phone VARCHAR(15);

ALTER TABLE STUDENT
ADD CONSTRAINT chk_phone
CHECK (CHAR_LENGTH(Phone) BETWEEN 10 AND 15);

ALTER TABLE STUDENT
ADD CONSTRAINT chk_student_name
CHECK (TRIM(Student_Name) <> '');

DESCRIBE DEPARTMENT;
DESCRIBE STUDENT;

RENAME TABLE STUDENT TO STUDENT_DETAILS;

ALTER TABLE STUDENT_DETAILS
DROP COLUMN Phone;

CREATE TABLE COURSE (
    Course_ID INT PRIMARY KEY,
    Course_Name VARCHAR(50) NOT NULL UNIQUE,
    Credits INT CHECK (Credits > 0),
    Dept_ID INT,
    FOREIGN KEY (Dept_ID) REFERENCES DEPARTMENT(Dept_ID)
);

TRUNCATE TABLE COURSE;

DROP TABLE COURSE;
```

### Part B: DML Commands

```sql
CREATE DATABASE HOSPITAL;

USE HOSPITAL;

CREATE TABLE PATIENT (
    Patient_ID INT PRIMARY KEY,
    Patient_Name VARCHAR(50),
    Age INT,
    Gender CHAR(1),
    Disease VARCHAR(50),
    Fees INT
);

INSERT INTO PATIENT VALUES
(201, 'Kumar', 45, 'M', 'Diabetes', 5000),
(202, 'Priya', 32, 'F', 'Fever', 2000),
(203, 'Ravi', 60, 'M', 'Heart Disease', 15000),
(204, 'Anu', 28, 'F', 'Asthma', 6000);

SELECT * FROM PATIENT;

SELECT * FROM PATIENT
WHERE Age > 40;

SELECT * FROM PATIENT
WHERE Disease = 'Diabetes';

UPDATE PATIENT
SET Fees = Fees + 500;

UPDATE PATIENT
SET Disease = 'Allergy'
WHERE Patient_Name = 'Anu';

DELETE FROM PATIENT
WHERE Fees < 3000;

SELECT * FROM PATIENT
ORDER BY Fees DESC;

SELECT AVG(Fees) AS Average_Fees
FROM PATIENT;

SELECT MAX(Fees) AS Highest_Fees
FROM PATIENT;
```

## Sample Output

### Database: COLLEGE

<img width="528" height="188" alt="image" src="https://github.com/user-attachments/assets/e72c2c38-dc44-430a-b404-bba24de3022a" />

<img width="583" height="250" alt="image" src="https://github.com/user-attachments/assets/2cc0e012-c186-4973-a293-9f08ee1409cc" />

### Database: HOSPITAL

<img width="629" height="206" alt="image" src="https://github.com/user-attachments/assets/d2e0ec9f-110c-477f-b3f9-3d44901284e8" />

<img width="640" height="141" alt="image" src="https://github.com/user-attachments/assets/1fd61a34-7fd8-4c98-bd67-c3151450e5e9" />

<img width="596" height="116" alt="image" src="https://github.com/user-attachments/assets/0c942563-7136-4165-b4ef-2afe0fd66f2f" />

<img width="614" height="146" alt="image" src="https://github.com/user-attachments/assets/1546be0e-7217-43e3-b189-c448963d0d3a" />

<img width="379" height="113" alt="image" src="https://github.com/user-attachments/assets/e9d1b1f6-059d-4662-b637-5077a474014d" />

<img width="253" height="116" alt="image" src="https://github.com/user-attachments/assets/59d2e3f3-1795-46f6-b6bd-e7e0ce6e56ad" />

## Result
Thus, the SQL program to implement DDL and DML commands was successfully executed. The databases and tables were created and modified using DDL commands, while data was successfully inserted, retrieved, updated, deleted, sorted, and analyzed using DML commands.
