SQL

SQL stands for Structured Query Language. It is a language used to interact with the database, i.e to create a database, to create a table in the database, to retrieve data or update a table in the database etc. SQL is an ANSI(American National Standards Institute) standard. Using SQL, we can do many things, for example – we can execute queries, we can insert records in a table, we can update records, we can create a database, we can create a table, we can delete a table etc.

Data manipulation language(DML)

Data manipulation Language or DML is used to access or manipulate data in the database. It allows us to perform below listed functions:
* Insert data or rows in database
* Delete data from database
* Retrieve or fetch data
* Update data in database.

Data definition language(DDL)

Data definition language or DDL allows to execute queries like CREATE, DROP and ALTER. That is, those queries which define the data.

Difference between primary key and unique constraints?

Primary key cannot have NULL value, the unique constraints can have NULL values. There is only one primary key in a table, but there can be multiple unique constrains. The primary key creates the cluster index automatically but the Unique key does not.

Views in SQL are kind of virtual tables. A view also has rows and columns as they are in a real table in the database. We can create a view by selecting fields from one or more tables present in the database. A View can either have all the rows of a table or specific rows based on certain condition.
The CREATE VIEW statement of SQL is used for creating Views.
Basic Syntax:
CREATE VIEW view_name AS
SELECT column1, column2.....
FROM table_name
WHERE condition;

view_name: Name for the View
table_name: Name of the table
condition: Condition to select rows
# Joins

Several types of SQL Joins -

1. INNER JOIN
* Self-join
2. OUTER JOIN
* LEFT JOIN
* RIGHT JOIN
* FULL JOIN
3. CROSS JOIN

CROSS JOIN is essentially the cartesian product between two elements expressed using SQL. Suppose, you need to have all the combinations possible in between two tables or even in a single table. You will need CROSS JOIN for doing this. 

4. Semi-join and Anti-join

Semi Join queries are generally executed in the form of subqueries where rows are picked up from the first table with respect to a condition (or a set of conditions) that is matched in the second table. Anti Join queries are the exact opposite. In Anti Join, rows are picked up from the first table with respect to a condition (or a set of conditions) that is not matched in the second table.

![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/SQL/semi%26antiJoin.JPG)

# Database Normalization

Database normalization is the process of organizing the attributes of the database to reduce or eliminate data redundancy (having the same data but at different places) .
Problems because of data redundancy
Data redundancy unnecessarily increases the size of the database as the same data is repeated in many places. Inconsistency problems also arise during insert, delete and update operations.

# Data integrity

Data integrity refers to the accuracy and consistency (validity) of data over its lifecycle. 

Data integrity as a state defines a data set that is both valid and accurate. On the other hand, data integrity as a process, describes measures used to ensure validity and accuracy of a data set or all data contained in a database or other construct. For instance, error checking and validation methods may be referred to as data integrity processes.

Data integrity may be compromised through:

* Human error, whether malicious or unintentional
* Transfer errors, including unintended alterations or data compromise during transfer from one device to another
* Bugs, viruses/malware, hacking, and other cyber threats
* Compromised hardware, such as a device or disk crash
* Physical compromise to devices

For databases, there are four types of data integrity.

* Entity Integrity: In a database, there are columns, rows, and tables. In a primary key, these elements are to be as numerous as needed for the data to be accurate, yet no more than necessary. None of these elements should be the same and none of these elements should be null. For example, a database of employees should have primary key data of their name and a specific “employee number.”
* Referential Integrity:Foreign keys in a database is a second table that can refer to a primary key table within the database. Foreign keys relate data that could be shared or null.For instance, employees could share the same role or work in the same department.
* Domain Integrity: All categories and values in a database are set, including nulls (e.g., N/A). The domain integrity of a database refers to the common ways to input and read this data. For instance, if a database uses monetary values to include dollars and cents, three decimal places will not be allowed.
* User-Defined Integrity:There are sets of data, created by users, outside of entity, referential and domain integrity. If an employer creates a column to input corrective action of employees, this data would be classified as “user-defined.”

