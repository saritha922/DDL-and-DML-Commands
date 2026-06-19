**Design a database schema to store employee information using appropriate DDL commands (CREATE, ALTER, DROP)**



&#x20;create table employee

&#x20;-> (emp\_id int primary key, Name varchar(50),Department varchar(30),salary decimal(10,2));



Query OK, 0 rows affected (0.1823 sec)



**Create a table named "Employees" with the following columns: EmployeeID (primary key), Name, Department, Salary**

create table employee

\-> (emp\_id int primary key, Name varchar(50),Department varchar(30),salary decimal(10,2));



Query OK, 0 rows affected (0.1823 sec)

&#x20;MySQL  localhost:3306 ssl  college\_db  SQL > desc employee;

+------------+---------------+------+-----+---------+-------+

| Field      | Type          | Null | Key | Default | Extra |

+------------+---------------+------+-----+---------+-------+

| emp\_id     | int           | NO   | PRI | NULL    |       |

| Name       | varchar(50)   | YES  |     | NULL    |       |

| Department | varchar(30)   | YES  |     | NULL    |       |

| salary     | decimal(10,2) | YES  |     | NULL    |       |

+------------+---------------+------+-----+---------+-------+





**Insert at least 5 rows of sample data into the "Employees" table using DML commands (INSERT)**

insert into employee values

&#x20;                                          -> (101,'Manasa','IT',50000),

&#x20;                                          -> (102,'Gopi','Non-IT',40000),

&#x20;                                          -> (103,'Dravan','IT',45000),

&#x20;                                          -> (104,'Sai','IT',40000),

&#x20;                                          -> (105,'Trisha','Non-IT',35000);

Query OK, 5 rows affected (0.0399 sec)



Records: 5  Duplicates: 0  Warnings: 0

&#x20;MySQL  localhost:3306 ssl  college\_db  SQL > select \* from employee;

+--------+--------+------------+----------+

| emp\_id | Name   | Department | salary   |

+--------+--------+------------+----------+

|    101 | Manasa | IT         | 50000.00 |

|    102 | Gopi   | Non-IT     | 40000.00 |

|    103 | Dravan | IT         | 45000.00 |

|    104 | Sai    | IT         | 40000.00 |

|    105 | Trisha | Non-IT     | 35000.00 |

+--------+--------+------------+----------+





**Update the salary of a specific employee using the UPDATE command**

update employee

\-> set salary =55000

\-> where emp\_id = 101;

Query OK, 1 row affected (0.0399 sec)



Rows matched: 1  Changed: 1  Warnings: 0

&#x20;MySQL  localhost:3306 ssl  college\_db  SQL > select \* from employee;

+--------+--------+------------+----------+

| emp\_id | Name   | Department | salary   |

+--------+--------+------------+----------+

|    101 | Manasa | IT         | 55000.00 |

|    102 | Gopi   | Non-IT     | 40000.00 |

|    103 | Dravan | IT         | 45000.00 |

|    104 | Sai    | IT         | 40000.00 |

|    105 | Trisha | Non-IT     | 35000.00 |

+--------+--------+------------+----------+





**Delete an employee record using the DELETE command**

&#x20;delete from employee

\-> where emp\_id = 103;

Query OK, 1 row affected (0.0392 sec)

&#x20;MySQL  localhost:3306 ssl  college\_db  SQL > select \* from employee;

+--------+--------+------------+----------+

| emp\_id | Name   | Department | salary   |

+--------+--------+------------+----------+

|    101 | Manasa | IT         | 55000.00 |

|    102 | Gopi   | Non-IT     | 40000.00 |

|    104 | Sai    | IT         | 40000.00 |

|    105 | Trisha | Non-IT     | 35000.00 |

+--------+--------+------------+----------+





**Use the SELECT command to retrieve specific data from the "Employees" table, such as all employees in a particular department or all employees with a salary above a certain threshold**



select \* from employee where department = 'IT';

+--------+--------+------------+----------+

| emp\_id | Name   | Department | salary   |

+--------+--------+------------+----------+

|    101 | Manasa | IT         | 55000.00 |

|    104 | Sai    | IT         | 40000.00 |

+--------+--------+------------+----------+



**Provide the complete DDL and DML commands used to create, populate, and query the database, along with sample output for each query.**



DML Commands

INSERT

UPDATE

DELETE





