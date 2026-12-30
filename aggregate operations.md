







**\*\*CREATING DATA BASE \*\***





\-- CREATE DATABASE COMDB;

\-- USE COMDB;



**\*\*CREATING TABLE\*\***





\-- CREATE TABLE DEPARTMENT(DEPT\_ID INT PRIMARY KEY,DEPT\_NAME VARCHAR(50),LOCATION VARCHAR(50));



**\*\* INSERTING TABLES\*\***





\-- INSERT INTO DEPARTMENT VALUES(1,'IT','BANGLORE'),(2,'HR','HYDERABAD'),(3,'MARKETING','CHENNAI'),(4,'FINANCE','MUMBAI'),(5,'SALES','DELHI');

\-- SELECT\*FROM DEPARTMENT;



\*\***CREATING ANOTHER ANOTHER TABLE\*\***





\-- CREATE TABLE Employee(

\-- emp\_id INT PRIMARY KEY,

\-- emp\_name varchar(50),

\-- salary DECIMAL(10,2),

\-- age INT,

\-- dept\_id INT,

\-- manager\_id INT,

\-- city VARCHAR(50),

\--  FOREIGN KEY(dept\_id)REFERENCES Department(dept\_id)

\--  );



**\*\* INSERTING VALUES\*\***





\-- INSERT INTO Employee VALUES

\-- (101,'Rahul',60000,25,1,NULL ,'Bangalore'),

\-- (102,'Priya',75000,28,1,101,'Bangalore'),

\-- (103,'Kiran',45000,24,2,101,'Hyderabad'),

\-- (104,'Sneha',90000,30,3,NULL,'Chennai'),

\-- (105,'Arjun',55000,26,2,103,'Hyderabad'),

\-- (106,'Menna',80000,29,3,104,'Chennai'),

\-- (107,'Vijay',40000,23,4,NULL,'Mumbai'),

\-- (108,'Ananya',95000,32,1,102,'Bangalore'),

\-- (109,'ravi',50000,27,5,NULL,'delhi'),

\-- (110,'divya',70000,28,5,109,'delhi');



**\*\* COUNT \& GROUP BY\*\***





SELECT DEPT\_ID , COUNT(\*) AS TOTAL\_Employees FROM Employee GROUP BY DEPT\_ID;

SELECT DEPT\_ID , COUNT(\*) AS TOTAL\_Employees FROM Employee GROUP BY DEPT\_ID



**\*\* HAVING \*\***





\-- HAVING COUNT(\*)>2;

\-- SELECT\*FROM Employee ORDER BY salary DESC;



**\*\*DISTINCT\*\***





\-- SELECT DISTINT city FROM EMPLOYEE;

\-- SELECT emp\_name,salary,

\-- CASE

\-- WHEN salary>=80000 THEN 'High Salary'

\-- WHEN salary>=50000 THEN 'Medium Salary'

\-- ELSE 'Low Salary'

\-- END AS salary\_category

\-- FROM Employee;

\-- SELECT emp\_name,salary

\-- FROM Employee



**\*\*ORDER BY\*\***





\-- ORDER BY salary DESC

\-- LIMIT 3;

\-- SELECT

\-- COUNT(\*) AS total\_employees,SUM(SALARY) AS total\_salary,AVG (salary) as AVERAGE\_SALARY,MAX(SALARY) AS HIGHEST\_SALARY,MIN(SALARY) AS LOWEST\_SALARY

\-- FROM Employee;

\-- USE COMDB;

\-- SELECT

\-- emp\_name,

\-- salary,

\-- ROW\_NUMBER() OVER (ORDER BY salary ASC ) AS salary\_rank

\-- FROM Employee;

\--USE COMDB;

\--SELECT

\--emp\_name,

\--salary,

\--RANK() OVER(

\-- PARTITION BY dept\_id

\--ORDER BY salary DESC

\--) AS dept\_rank

\--FROM Employee;

