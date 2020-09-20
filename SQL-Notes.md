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