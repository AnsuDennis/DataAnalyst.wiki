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