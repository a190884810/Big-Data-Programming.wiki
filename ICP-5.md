# Lesson 4 Hive

## Tiancheng Xie 18

### Sqoop operation Learning
* Create table in MySQL and Import into HDFS through Sqoop
* Export table from HDFS to MySQL


### Step:1

* Start the MySQL service with the below command:
* sudo service mysqldstart
* And enter MySQL shell using the below command:
* mysql-u root -pcloudera

![](https://github.com/a190884810/Big-Data-Programming/blob/master/ICP5/Documentation/1.png?raw=true)

Step:2
* Command to list database 
* if already existing:
* show databases;
* Command to create a new database:
* create database db1;
* Command for using the database:
* use db1;

![](https://github.com/a190884810/Big-Data-Programming/blob/master/ICP5/Documentation/2.png?raw=true)


* Step:3
* Also creating table, inserting values inside table is done using the following syntax.
* create table <table name>(column name1, column name 2);
* insert into <table name> values(column1 value1, column2 value1);

![](https://github.com/a190884810/Big-Data-Programming/blob/master/ICP5/Documentation/3.png?raw=true)
![](https://github.com/a190884810/Big-Data-Programming/blob/master/ICP5/Documentation/4.png?raw=true)

* For export
![](https://github.com/a190884810/Big-Data-Programming/blob/master/ICP5/Documentation/5.png?raw=true)
![](https://github.com/a190884810/Big-Data-Programming/blob/master/ICP5/Documentation/6.png?raw=true)

* Table and Schema 
* Creation through HQL Scripthive
* –f tables-schema.hqlNote: 
* 1.Download the data (data/employees from SourceCodeLink)
* 2.Change the location of data in file based on your data.
* 3.Comment lines (--) with DB in HQL File (3 lines)

![](https://github.com/a190884810/Big-Data-Programming/blob/master/ICP5/Documentation/7.png?raw=true)
![](https://github.com/a190884810/Big-Data-Programming/blob/master/ICP5/Documentation/8.png?raw=true)
![](https://github.com/a190884810/Big-Data-Programming/blob/master/ICP5/Documentation/9.png?raw=true)

* The Data from Hive Table has been transferred to the MySQL Table
![](https://github.com/a190884810/Big-Data-Programming/blob/master/ICP5/Documentation/10.png?raw=true)
![](https://github.com/a190884810/Big-Data-Programming/blob/master/ICP5/Documentation/11.png?raw=true)

* Choose one of following datasets
* Employees
![](https://github.com/a190884810/Big-Data-Programming/blob/master/ICP5/Documentation/12.png?raw=true)

Four queries:
* query1.
* select name,SUM(salary) FROM employees GROUP BY name;


* query2.
* select name,salary From employees order by salary desc limit 10;
![](https://github.com/a190884810/Big-Data-Programming/blob/master/ICP5/Documentation/13.png?raw=true)
* query3.
* select name,SUM(salary) From employees where name="Todd Jones" GROUP BY name;

![](https://github.com/a190884810/Big-Data-Programming/blob/master/ICP5/Documentation/14.png?raw=true)

* query4.

* SELECT name, count(1) AS count FROM employees GROUP BY name ORDER BY name;

![](https://github.com/a190884810/Big-Data-Programming/blob/master/ICP5/Documentation/15.png?raw=true)
