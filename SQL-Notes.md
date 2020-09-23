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

Data Control Language (DCL) 
allows to control access to db. eg : grant, revoke 

Difference between primary key and unique constraints?

Primary key cannot have NULL value, the unique constraints can have NULL values. There is only one primary key in a table, but there can be multiple unique constrains. The primary key creates the cluster index automatically but the Unique key does not.

Views 

Views in SQL are kind of virtual tables. A view also has rows and columns as they are in a real table in the database. We can create a view by selecting fields from one or more tables present in the database. A View can either have all the rows of a table or specific rows based on certain condition.
The CREATE VIEW statement of SQL is used for creating Views.

**Basic Syntax:**
CREATE VIEW view_name AS
SELECT column1, column2.....
FROM table_name
WHERE condition;
* view_name: Name for the View
* table_name: Name of the table
* condition: Condition to select rows


foreign key

A Foreign key is a field which can uniquely identify each row in another table. And this constraint is used to specify a field as Foreign key. That is, this field points to primary key of another table. This usually creates a kind of link between the two tables.

Syntax:

CREATE TABLE Orders
(
O_ID int NOT NULL,
ORDER_NO int NOT NULL,
C_ID int,
PRIMARY KEY (O_ID),
FOREIGN KEY (C_ID) REFERENCES Customers(C_ID)
)

# Joins

An SQL Join statement is used to combine data or rows from two or more tables based on a common field between them. Different types of Joins are:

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

# Index

Indexing is a way to optimize the performance of a database by minimizing the number of disk accesses required when a query is processed. It is a data structure technique which is used to quickly locate and access the data in a database.

Indexes are created using a few database columns.

The first column is the Search key that contains a copy of the primary key or candidate key of the table. These values are stored in sorted order so that the corresponding data can be accessed quickly.
Note: The data may or may not be stored in sorted order.
The second column is the Data Reference or Pointer which contains a set of pointers holding the address of the disk block where that particular key value can be found.

The indexing has various attributes:

* Access Types: This refers to the type of access such as value based search, range access, etc.
* Access Time: It refers to the time needed to find particular data element or set of elements.
* Insertion Time: It refers to the time taken to find the appropriate space and insert a new data.
* Deletion Time: Time taken to find an item and delete it as well as update the index structure.
* Space Overhead: It refers to the additional space required by the index.

There are primarily three methods of indexing:

* Clustered Indexing
* Non-Clustered or Secondary Indexing
* Multilevel Indexing

**Clustered Indexing**
When more than two records are stored in the same file these types of storing known as cluster indexing.Only one clustered index per table while table can have more non clustered index.
Primary Indexing:
This is a type of Clustered Indexing wherein the data is sorted according to the search key and the primary key of the database table is used to create the index. It is a default format of indexing where it induces sequential file organization. As primary keys are unique and are stored in a sorted manner, the performance of the searching operation is quite efficient.

**Non-clustered or Secondary Indexing**
A non clustered index just tells us where the data lies, i.e. it gives us a list of virtual pointers or references to the location where the data is actually stored. Data is not physically stored in the order of the index. Instead, data is present in leaf nodes. For eg. the contents page of a book.

**Multilevel Indexing**
With the growth of the size of the database, indices also grow. As the index is stored in the main memory, a single-level index might become too large a size to store with multiple disk accesses. The multilevel indexing segregates the main block into various smaller blocks so that the same can stored in a single block. The outer blocks are divided into inner blocks which in turn are pointed to the data blocks. This can be easily stored in the main memory with fewer overheads.


Trigger 

special stored procedure executed auto in place or after data modifications. allows t2 execute a batch of code when an insert, update or any other query is executed against specific table 

Aggregate & scalar func

agrregate fn r to calculate maths and return single value. calc done on columns in table eg : sum, count 
retruns single value based on input value . eg : ucase(), lcase() 

Collation 

collation is defined as set of rules which determine how data can b sorted as well as compared. Diff types of collation sensitivity 
* case sensitivity 
* kana sensitivity 
* width sensitivity
* accent 


STUFF() can be used to stuff a string into another string. It inserts the string at a given position, and deletes the number of characters specified from the original string.
REPLACE() replaces all the specified characters with new characters.
SUBSTRING returns the part of the string from a given string_expression.

DECLARE @str VARCHAR(35) = 'ABCDEFGH'    
SELECT @str, STUFF(@str,4,5,'_STUFF')  --> Stuff is not in Oracle 

DECLARE @str VARCHAR(35) = 'ABCDEFGH'    
SELECT @str, REPLACE(@str,'DEFGH','_REPLACE')  

DECLARE @str VARCHAR(35) = 'ABCDEFGH'    
SELECT @str, SUBSTRING(@str,1,3)  
Database Normalization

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

