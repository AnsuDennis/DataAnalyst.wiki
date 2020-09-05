A Data Analyst is a professional whose sole role is to play around with data and gather hidden insights for the benefit of a business. 

# Basic Data Analyst Interview Questions

**Data Mining vs Data Analysis**

Data Mining is often used to identify patterns in the data stored. It is mostly used for Machine Learning, and analysts have to just recognize the patterns with the help of algorithms. Whereas, Data Analysis is used to gather insights from raw data, which has to be cleaned and organized before performing the analysis.
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/data/DAvsDM.JPG)

**Data Analysis**

Data analysis is the process of collecting, cleansing, interpreting, transforming and modeling data to gather insights and generate reports to gain business profits. Refer to the image below to know the various steps involved in the process.
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/data/DAProcess.JPG)
* **Collect Data**: The data gets collected from various sources and is stored so that it can be cleaned and prepared. In this step, all the missing values and outliers are removed.
* **Analyse Data**: Once the data is ready, the next step is to analyze the data. A model is run repeatedly for improvements. Then, the mode is validated to check whether it meets the business requirements.
* **Create Reports**: Finally, the model is implemented and then reports thus generated are passed onto the stakeholders.

Data Mining and Data Profiling

Data Mining: Data Mining refers to the analysis of data with respect to finding relations that have not been discovered earlier. It mainly focuses on the detection of unusual records, dependencies and cluster analysis.

Data Profiling: Data Profiling refers to the process of analyzing individual attributes of data. It mainly focuses on providing valuable information on data attributes such as data type, frequency etc.

Data Cleansing

Data Cleansing or Wrangling or Data Cleaning is the process of identifying and removing errors to enhance the quality of data. You can refer to the below image to know the various ways to deal with missing data.
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/data/DataCleansing.JPG)

Data Validation

Data Validation is the process of validating data. This step mainly has two processes involved in it. These are Data Screening and Data Verification.
* Data Screening: Different kinds of algorithms are used in this step to screen the entire data to find out any inaccurate values.
* Data Verification: Each and every suspected value is evaluated on various use-cases, and then a final decision is taken on whether the value has to be included in the data or not.

Verify developed data model

Below are a few criteria which I think are a must to be considered to decide whether a developed data model is good or not:
* A model developed for the dataset should have predictable performance. This is required to predict the future.
* A model is said to be a good model if it can easily adapt to changes according to business requirements.
* If the data gets changed, the model should be able to scale according to the data.
* The model developed should also be able to easily consumed by the clients for actionable and profitable results.

Retrain the model

Business data keeps changing on a day-to-day basis, but the format doesn’t change. As and when a business operation enters a new market, sees a sudden rise of opposition or sees its own position rising or falling, it is recommended to retrain the model. So, as and when the business dynamics change, it is recommended to retrain the model with the changing behaviors of customers.

Few problems that data analyst usually encounter

The following are a few problems that are usually encountered while performing data analysis.
* Presence of Duplicate entries and spelling mistakes, reduce data quality.
* If you are extracting data from a poor source, then this could be a problem as you would have to spend a lot of time cleaning the data.
* When you extract data from sources, the data may vary in representation. Now, when you combine data from these sources, it may happen that the variation in representation could result in a delay.
* Lastly, if there is incomplete data, then that could be a problem to perform analysis of data.

KNN imputation method

KNN imputation method is used to impute the missing attribute values which are imputed by the attribute values that are most similar to the attribute whose values are missing. The similarity of the two attributes is determined by using the distance functions.

Framework developed by Apache for processing large dataset for an application in a distributed computing environment

The complete Hadoop Ecosystem was developed for processing large dataset for an application in a distributed computing environment. The Hadoop Ecosystem consists of the following Hadoop components.
* HDFS -> Hadoop Distributed File System
* YARN -> Yet Another Resource Negotiator
* MapReduce -> Data processing using programming
* Spark -> In-memory Data Processing
* PIG, HIVE-> Data Processing Services using Query (SQL-like)
* HBase -> NoSQL Database
* Mahout, Spark MLlib -> Machine Learning
* Apache Drill -> SQL on Hadoop
* Zookeeper -> Managing Cluster
* Oozie -> Job Scheduling
* Flume, Sqoop -> Data Ingesting Services
* Solr & Lucene -> Searching & Indexing 
* Ambari -> Provision, Monitor and Maintain cluster

# Data Analyst Interview Questions: Excel

Microsoft Excel is one of the simplest and most powerful software applications available out there. It lets users do quantitative analysis, statistical analysis with an intuitive interface for data manipulation, so much so that its usage spans across different domains and professional requirements. This is an important field that gives a head-start for becoming a Data Analyst.

Waterfall chart 

Waterfall chart shows both positive and negative values which lead to the final result value. For example, if you are analyzing a company’s net income, then you can have all the cost values in this chart. With such kind of a chart, you can visually, see how the value from revenue to the net income is obtained when all the costs are deducted.

How can you highlight cells with negative values in Excel

You can highlight cells with negative values in Excel by using the conditional formatting. Below are the steps that you can follow:
* Select the cells which you want to highlight with the negative values.
* Go to the Home tab and click on the Conditional Formatting option
* Go to the Highlight Cell Rules and click on the Less Than option.
* In the dialog box of Less Than, specify the value as 0.
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/excel/Excel1.JPG)

How can you clear all the formatting without actually removing the cell contents

Sometimes you may want to remove all the formatting and just want to have the basic/simple data. To do this, you can use the ‘Clear Formats’ options found in the Home Tab. You can evidently see the option when you click on the ‘Clear’ drop down.
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/excel/Excel2.JPG)

Pivot Table

A Pivot Table is a simple feature in Microsoft Excel which allows you to quickly summarize huge datasets. It is really easy to use as it requires dragging and dropping rows/columns headers to create reports.
A Pivot table is made up of four different sections:
* Values Area: Values are reported in this area
* Rows Area: The headings which are present on the left of the values.
* Column Area: The headings at the top of the values area makes the columns area.
* Filter Area: This is an optional filter used to drill down in the data set.
we can create one Pivot Table from multiple different tables when there is a connection between these tables.

How can we select all blank cells in Excel

If you wish to select all the blank cells in Excel, then you can use the **Go To Special Dialog Box** in Excel. Below are the steps that you can follow to select all the blank cells in Excel.
* First, select the entire dataset and **press F5**. This will open a **Go To Dialog Box**.
* Click the **‘Special‘** button which will open a **Go To special Dialog box**.
* After that, select the **Blanks **and click on **OK**.
The final step will select all the blank cells in your dataset.

Common questions you should ask a client before creating a dashboard

Well, the answer to this question varies on a case-to-case basis. But, here are a few common questions that you can ask while creating a dashboard in Excel.
* Purpose of the Dashboards
* Different data sources
* Usage of the Excel Dashboard
* The frequency at which the dashboard needs to be updated
* The version of Office the client uses.

Print Area 

A Print Area in Excel is a range of cells that you designate to print whenever you print that worksheet. For example, if you just want to print the first 20 rows from the entire worksheet, then you can set the first 20 rows as the Print Area.

Now, to set the Print Area in Excel, you can follow the below steps:
* Select the cells for which you want to set the Print Area.
* Then, click on the Page Layout Tab.
* Click on Print Area.
* Click on Set Print Area.

What steps can you take to handle slow Excel workbooks

* Try using manual calculation mode.
* Maintain all the referenced data in a single sheet.
* Often use excel tables and named ranges.
* Use Helper columns instead of array formulas.
* Try to avoid using entire rows or columns in references.
* Convert all the unused formulas to values.

Multiple sorting

Multiple sorting refers to the sorting of a column and then sorting the other column by keeping the first column intact. In Excel, you can definitely sort multiple columns at a one time.

To do multiple sorting, you need to use the **Sort Dialog Box**. Now, to get this, you can select the data that you want to sort and then click on the **Data Tab**. After that, click on the **Sort icon**.

In this Dialog box, you can specify the details for one column, and then sort to another column, by clicking on the **Add Level** button.

# Data Analyst Interview Questions: Statistics

Statistics is a branch of mathematics dealing with data collection and organization, analysis, interpretation, and presentation. Statistics can be divided into two categories: Differential and Inferential Statistics.

Normal Distribution

Normal Distribution is one of the most important and widely used distributions in statistics. Commonly known as the Bell Curve or Gaussian curve, normal distributions, measure how much values can differ in their means and in their standard deviations. Refer to the below image.
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/NormalDist.JPG)
As you can see in the above image, data is usually distributed around a central value without any bias to the left or right side. Also, the random variables are distributed in the form of a symmetrical bell-shaped curve.

A/B Testing

A/B testing is the statistical hypothesis testing for a randomized experiment with two variables A and B. Also known as the split testing, it is an analytical method that estimates population parameters based on sample statistics. This test compares two web pages by showing two variants A and B, to a similar number of visitors, and the variant which gives better conversion rate wins.

The goal of A/B Testing is to identify if there are any changes to the web page. For example, if you have a banner ad on which you have spent an ample amount of money. Then, you can find out the return of investment i.e. the click rate through the banner ad.  

statistical power of sensitivity

The statistical power of sensitivity is used to validate the accuracy of a classifier. This classifier can be either Logistic Regression, Support Vector Machine, Random Forest etc.

If I have to define sensitivity, then sensitivity is nothing but the ratio of Predicted True Events to Total Events. Now, True Events are the events which were true and the model also predicts them as true.
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/Seasonality.JPG)

Alternative Hypothesis

To explain the Alternative Hypothesis, you can first explain what the null hypothesis is. Null Hypothesis is a statistical phenomenon that is used to test for possible rejection under the assumption that result of chance would be true.

After this, you can say that the alternative hypothesis is again a statistical phenomenon which is contrary to the Null Hypothesis. Usually, it is considered that the observations are a result of an effect with some chance of variation.

Univariate, bivariate and multivariate analysis

The differences between univariate, bivariate and multivariate analysis are as follows:
* Univariate: A descriptive statistical technique that can be differentiated based on the count of variables involved at a given instance of time.
* Bivariate: This analysis is used to find the difference between two variables at a time.
* Multivariate: The study of more than two variables is nothing but multivariate analysis. This analysis is used to understand the effect of variables on the responses.

Eigenvectors and Eigenvalues

Eigenvectors: Eigenvectors are basically used to understand linear transformations. These are calculated for a correlation or a covariance matrix.
For definition purposes, you can say that Eigenvectors are the directions along which a specific linear transformation acts either by flipping, compressing or stretching.

Eigenvalue: Eigenvalues can be referred to as the strength of the transformation or the factor by which the compression occurs in the direction of eigenvectors.

difference between 1-Sample T-test, and 2-Sample T-test

T-Tests are a type of hypothesis tests, by which you can compare means. Each test that you perform on your sample data, brings down your sample data to a single value i.e. T-value.  Refer below for the formula.
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/tValue.JPG)
Now, to explain this formula, you can use the analogy of the signal-to-noise ratio, since the formula is in a ratio format.

Here, the numerator would be a signal and the denominator would be the noise.

So, to calculate 1-Sample T-test, you have to subtract the null hypothesis value from the sample mean. If your sample mean is equal to 7 and the null hypothesis value is 2, then the signal would be equal to 5.

So, we can say that the difference between the sample mean and the null hypothesis is directly proportional to the strength of the signal.

Now, if you observe the denominator which is the noise, in our case it is the measure of variability known as the standard error of the mean. So, this basically indicates how accurately your sample estimates the mean of the population or your complete dataset.

So, you can consider that noise is indirectly proportional to the precision of the sample.

Now, the ratio between the signal-to-noise is how you can calculate the T-Test 1. So, you can see how distinguishable your signal is from the noise.

To calculate, 2-Sample Test, you need to find out the ratio between the difference of the two samples to the null hypothesis.

So, if I have to summarize for you, the 1-Sample T-test determines how a sample set holds against a mean, while the 2-Sample T-test determines if the mean between 2 sample sets is really significant for the entire population or purely by chance.

Hypothesis Testing

The different types of hypothesis testing are as follows:

* T-test: T-test is used when the standard deviation is unknown and the sample size is comparatively small.
* Chi-Square Test for Independence: These tests are used to find out the significance of the association between categorical variables in the population sample.
* Analysis of Variance (ANOVA): This kind of hypothesis testing is used to analyze differences between the means in various groups. This test is often used similarly to a T-test but, is used for more than two groups.
* Welch’s T-test: This test is used to find out the test for equality of means between two population samples.

How to represent a Bayesian Network in the form of Markov Random Fields (MRF)

To represent a Bayesian Network in the form of Markov Random Fields, you can consider the following examples:

Consider two variables which are connected through an edge in a Bayesian network, then we can have a probability distribution that factorizes into a probability of A and then the probability of B. Whereas, the same network if we mention in Markov Random Field, it would be represented as a single potential function. Refer below:
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/Bayesian1.JPG)
Well, that was a simple example to start with.  Now, moving onto a complex example where one variable is a parent of the other two. Here A is the parent variable and it points down to B and C. In such a case, the probability distribution would be equal to the probability of A and the conditional probability of B given A and C given A. Now, if you have to convert this into Markov Random Field, the factorization of the similarly structured graph, where we have the potential function of A/B edge and a potential function for A/C edge. Refer to the image below.
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/Bayesian2.JPG)

difference between variance and covariance

Variance and Covariance are two mathematical terms which are used frequently in statistics. Variance basically refers to how apart numbers are in relation to the mean. Covariance, on the other hand, refers to how two random variables will change together. This is basically used to calculate the correlation between variables.

# Data Analyst Interview Questions: SAS

Statistical Analysis System(SAS) provided by SAS Institute itself is the most popular Data Analytics tool in the market. In simple words, SAS can process complex data and generate meaningful insights that would help organizations make better decisions or predict possible outcomes in the near future. So, this lets you mine, alter, manage and retrieve data from different sources and analyze it.

Interleaving in SAS

Interleaving in SAS means combining individual sorted SAS data sets into one sorted data set. You can interleave data sets using a SET statement along with a BY statement.In the example that you can see below, the data sets are sorted by the variable Age.
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/SAS/InterleavingSAS.JPG)
We can sort and then join the data sets on Age by writing the following query:
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/SAS/SASQuery1.JPG)

syntax style of writing code in SAS

The basic syntax style of writing code in SAS is as follows:

1. Write the DATA statement which will basically name the dataset.
1. Write the INPUT statement to name the variables in the data set.
1. All the statements should end with a semi-colon.
1. There should be a proper space between word and a statement.

difference between the Do Index, Do While and the Do Until loop

Do loop is used to execute a block of code repeatedly, based on a condition. You can refer to the image below to see the workflow of the Do loop.
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/SAS/DoLoop.JPG)
* Do Index loop: We use an index variable as a start and stop value for **Do Index loop**. The SAS statements get executed repeatedly till the index variable reaches its final value.
* Do While Loop: The **Do While** loop uses a WHILE condition. This Loop executes the block of code when the condition is true and keeps executing it, till the condition becomes false. Once the condition becomes false, the loop is terminated.
* Do Until Loop: The Do Until loop uses an **Until **condition. This Loop executes the block of code when the condition is false and keeps executing it, till the condition becomes true. Once the condition becomes true, the loop is terminated.
If you have to explain with respect to the code, then let us say we want to calculate the SUM and the number of variables.

For the loops you can write the code as follows:
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/SAS/DoIndex.JPG)
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/SAS/DoWhile.JPG)
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/SAS/DoUntil.JPG)

ANYDIGIT function in SAS

The ANYDIGIT function is used to search for a character string. After the string is found it will simply return the desired string.

Difference between VAR X1 – X3 and VAR X1 — X3

When you specify sing dash between the variables, then that specifies consecutively numbered variables. Similarly, if you specify the Double Dash between the variables, then that would specify all the variables available within the dataset.

**For Example:**

Consider the following data set:
Data Set: ID NAME X1 X2 Y1 X3

Then, X1 – X3 would return X1 X2 X3

and X1 — X3 would return  X1 X2 Y1 X3

trailing 

The trailing @ is commonly known as the column pointer. So, when we use the trailing @, in the Input statement, it gives you the ability to read a part of the raw data line, test it and decide how can the additional data be read from the same record.
* The single trailing @ tells the SAS system to “hold the line”.
* The double trailing @@ tells the SAS system to “hold the line more strongly”.
An Input statement ending with @@ instructs the program to release the current raw data line only when there are no data values left to be read from that line. The @@, therefore, holds the input record even across multiple iterations of the data step.

**What would be the result of the following SAS function (given that 31 Dec 2017 is Saturday)?**

**Weeks  = intck (‘week’,’31 dec 2017’d,’01jan2018’d);**
**Years    = intck (‘year’,’31 dec 2017’d,’01jan2018’d);**
**Months = intck (‘month’,’31 dec 2017’d,’01jan2018’d);**

Here, we will calculate the weeks between 31st December 2017 and 1st January 2018. 31st December 2017 was a Saturday. So 1st January 2018 will be a Sunday in the next week.
* Hence, Weeks = 1 since both the days are in different weeks.
* Years = 1 since both the days are in different calendar years.
* Months = 1 since both the days are in different months of the calendar.

PROC SQL

PROC SQL is nothing but a simultaneous process for all the observations. The following steps occur when a PROC SQL gets executed:

* SAS scans each and every statement in the SQL procedure and checks the syntax errors.
* The SQL optimizer scans the query inside the statement. So, the SQL optimizer basically decides how the SQL query should be executed in order to minimize the runtime.
* If there are any tables in the FROM statement, then they are loaded into the data engine where they can then be accessed in the memory.
* Codes and Calculations are executed.
* The Final Table is created in the memory.
* The Final Table is sent to the output table described in the SQL statement.


If you are given an unsorted data set, how will you read the last observation to a new dataset

We can read the last observation to a new dataset using end = dataset option.

For example:
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/SAS/newDataset.JPG)
Where newdataset is a new data set to be created and olddataset is the existing data set. last is the temporary variable (initialized to 0) which is set to 1 when the set statement reads the last observation.

differences between the sum function and using “+” operator

The SUM function returns the sum of non-missing arguments whereas “+” operator returns a missing value if any of the arguments are missing. Consider the following example.
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/SAS/Sumvs+1.JPG)
In the output, the value of y is missing for 4th, 5th, and 6th observation as we have used the “+” operator to calculate the value of y.
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/SAS/Sumvs+2.JPG)

# Data Analyst Interview Questions: SQL

RDBMS is one of the most commonly used databases till date, and therefore SQL skills are indispensable in most of the job roles such as a Data Analyst. Knowing Structured Query Language, boots your path on becoming a data analyst, as it will be clear in your interviews that you know how to handle databases. 

Default port for SQL

The default TCP port assigned by the official Internet Number Authority(IANA) for SQL server is 1433.

Database Management System (DBMS) 

A Database Management System (DBMS) is a software application that interacts with the user, applications and the database itself to capture and analyze data. The data stored in the database can be modified, retrieved and deleted, and can be of any type like strings, numbers, images etc.

There are mainly 4 types of DBMS, which are Hierarchical, Relational, Network, and Object-Oriented DBMS.
* Hierarchical DBMS:  As the name suggests, this type of DBMS has a style of predecessor-successor type of relationship. So, it has a structure similar to that of a tree, wherein the nodes represent records and the branches of the tree represent fields.
* Relational DBMS (RDBMS): This type of DBMS, uses a structure that allows the users to identify and access data in relation to another piece of data in the database.
* Network DBMS: This type of DBMS supports many to many relations wherein multiple member records can be linked.
* Object-oriented DBMS: This type of DBMS uses small individual software called objects. Each object contains a piece of data and the instructions for the actions to be done with the data.

ACID 

ACID is an acronym for Atomicity, Consistency, Isolation, and Durability. This property is used in the databases to ensure whether the data transactions are processed reliably in the system or not. If you have to define each of these terms, then you can refer below.
* Atomicity: Refers to the transactions which are either completely successful or failed. Here a transaction refers to a single operation. So, even if a single transaction fails, then the entire transaction fails and the database state is left unchanged.
* Consistency: This feature makes sure that the data must meet all the validation rules. So, this basically makes sure that the transaction never leaves the database without completing its state.
* Isolation: Isolation keeps transactions separated from each other until they’re finished. So basically each and every transaction is independent. 
* Durability: Durability makes sure that your committed transaction is never lost. So, this guarantees that the database will keep track of pending changes in such a way that even if there is a power loss, crash or any sort of error the server can recover from an abnormal termination.

Normalization

Normalization is the process of organizing data to avoid duplication and redundancy. There are many successive levels of normalization. These are called normal forms. Each consecutive normal form depends on the previous one. The first three normal forms are usually adequate.
1. First Normal Form (1NF) – No repeating groups within rows
1. Second Normal Form (2NF) – Every non-key (supporting) column value is dependent on the whole primary key.
1. Third Normal Form (3NF) – Dependent solely on the primary key and no other non-key (supporting) column value.
1. Boyce- Codd Normal Form (BCNF) –  BCNF is the advanced version of 3NF. A table is said to be in BCNF if it is 3NF and for every X ->Y, relation X should be the super key of the table.

Some of the advantages are:
* Better Database organization
* More Tables with smaller rows
* Efficient data access
* Greater Flexibility for Queries
* Quickly find the information
* Easier to implement Security
* Allows easy modification
* Reduction of redundant and duplicate data
* More Compact Database
* Ensure Consistent data after modification

Joins 

The various types of joins used to retrieve data between tables are Inner Join, Left Join, Right Join and Full Outer Join. 
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/SQL/Joins.JPG)
* Inner join: Inner Join in MySQL is the most common type of join. It is used to return all the rows from multiple tables where the join condition is satisfied. 
* Left Join:  Left Join in MySQL is used to return all the rows from the left table, but only the matching rows from the right table where the join condition is fulfilled.
* Right Join: Right Join in MySQL is used to return all the rows from the right table, but only the matching rows from the left table where the join condition is fulfilled.
* Full Join: Full join returns all the records when there is a match in any of the tables. Therefore, it returns all the rows from the left-hand side table and all the rows from the right-hand side table.

Suppose you have a table of employee details consisting of columns names (employeeId, employeeName), and you want to fetch alternate records from a table. How do you think you can perform this task

You can fetch alternate tuples by using the row number of the tuple. Let us say if we want to display the employeeId, of even records, then you can use the mod function and simply write the following query:

Select employeeId from (Select rownumber, employeeId from employee) where mod(rownumber,2)=0

where ‘employee’ is the table name. Similarly, if you want to display the employeeId of odd records, then you can write the following query

Select employeeId from (Select rownumber, employeeId from employee) where mod(rownumber ,2)=1

Consider the following two tables
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/SQL/tableEx1.JPG)
Now, write a query to get the list of customers who took the course more than once on the same day. The customers should be grouped by customer, and course and the list should be ordered according to the most recent date.
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/SQL/tableEx1-OP.JPG)

Consider the below Employee_Details table. Here the table has various features such as Employee_Id, EmployeeName, Age, Gender, and Shift. The Shift has m = Morning Shift and e = Evening Shift. Now, you have to swap the ‘m’ and the ‘e’ values and vice versa, with a single update query. 
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/SQL/tableEx2.JPG)

UPDATE Employee_Details SET Shift = CASE Shift WHEN 'm' THEN 'e' ELSE 'm' END
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/SQL/tableEx2-OP.JPG)

Write a SQL query to get the third highest salary of an employee from Employee_Details table as illustrated below.

![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/SQL/tableEx3.JPG)
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/SQL/tableEx3-OP.JPG)

difference between NVL and NVL2 functions in SQL

NVL(exp1, exp2) and NVL2(exp1, exp2, exp3) are functions which check whether the value of exp1 is null or not.

If we use NVL(exp1,exp2) function, then if exp1 is not null, then the value of exp1 will be returned; else the value of exp2 will be returned. But, exp2 must be of the same data type of exp1.

Similarly, if we use NVL2(exp1, exp2, exp3) function, then if exp1 is not null, exp2 will be returned, else the value of exp3 will be returned.

# Data Analyst Interview Questions: Tableau

Tableau is a business intelligence software which allows anyone to connect to the respective data. It visualizes and creates interactive, shareable dashboards. knowing Tableau will enhance your understanding of Data Analysis and Data Visualization.

Power BI vs Tableau

Dual Axis

Dual Axis is a phenomenon provided by Tableau. This helps the users to view two scales of two measures in the same graph. Websites such as Indeed.com make use of dual axis to show the comparison between two measures and the growth of these two measures in a septic set of years. Dual axes let you compare multiple measures at once, having two independent axes layered on top of one another. Refer to the below image to see how it looks
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Tableau/DualAxis.JPG)

difference between joining and blending in Tableau

The **Joining **term is used when you are combining data from the same source, for example, worksheet in an Excel file or tables in an Oracle database. While **blending **requires two completely defined data sources in your report.

How to create a calculated field in Tableau

To create a calculated field in Tableau, you can follow the below steps:

Click the drop down to the right of Dimensions on the Data pane and select “Create > Calculated Field”to open the calculation editor.
Name the new field and create a formula.
Take a look at the snapshot below:
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Tableau/CalculatedField.JPG)

view underlying SQL Queries in Tableau?

To view the underlying SQL Queries in Tableau, we mainly have two options:

* Use the Performance Recording Feature: You have to create a Performance Recording to record the information about the main events you interact with the workbook. Users can view the performance metrics in a workbook created by Tableau.
* * Help -> Settings and Performance -> Start Performance Recording.
* * Help -> Setting and Performance -> Stop Performance Recording.
* Reviewing the Tableau Desktop Logs: You can review the Tableau Desktop Logs located at C:UsersMy/DocumentsMy/Tableau Repository. For live connection to the data source, you can check log.txt and tabprotosrv.txt files. For an extract, check tdeserver.txt file.

Design a view in a map such that if a user selects any country, the states under that country has to show profit and sales

According to your question, you must have a country, state, profit and sales fields in your dataset.

* Double-click on the country field.
* Drag the state and drop it into Marks card.
* Drag the sales and drop it into size.
* Drag profit and drop it into color.
* Click on size legend and increase the size.
* Right-click on the country field and select show quick filter.
* Select any country now and check the view.

Difference between heat map and tree map

A heat map is used for comparing categories with color and size. With heat maps, you can compare two different measures together. A treemap is a powerful visualization that does the same as that of the heat map. Apart from that, it is also used for illustrating hierarchical data and part-to-whole relationships.
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Tableau/HeatVsTreeMap.JPG)


aggregation and disaggregation of data

**Aggregation of data**: Aggregation of data refers to the process of viewing numeric values or the measures at a higher and more summarized level of data. When you place a measure on a shelf, Tableau will automatically aggregate your data. You can determine whether the aggregation has been applied to a field or not, by simply looking at the function. This is because the function always appears in front of the field’s name when it is placed on a shelf.

Example: Sales field will become SUM(Sales) after aggregation.

You can aggregate measures using Tableau only for relational data sources. Multidimensional data sources contain aggregated data only. In Tableau, multidimensional data sources are supported only in Windows.

**Disaggregation of data**: Disaggregation of data allows you to view every row of the data source which can be useful while analyzing measures.

Example: Consider a scenario where you are analyzing results from a product satisfaction survey. Here the Age of participants is along one axis. Now, you can aggregate the Age field to determine the average age of participants, or you can disaggregate the data to determine the age at which the participants were most satisfied with their product.

how to create stories in Tableau

Stories are used to narrate a sequence of events or make a business use-case. The Tableau Dashboard provides various options to create a story. Each story point can be based on a different view or dashboard, or the entire story can be based on the same visualization, just seen at different stages, with different marks filtered and annotations added.

To create a story in Tableau you can follow the below steps:

* Click the **New Story** tab.
* In the lower-left corner of the screen, choose a size for your story. Choose from one of the predefined sizes, or set a custom size, in pixels.
* By default, your story gets its title from its sheet name. To **edit **it, double-click the title. You can also change your title’s font, color, and alignment. Click Apply to view your changes.
* To start building your story, drag a sheet from the **Story tab** on the left and drop it into the **center of the view**.
* Click **Add **a caption to **summarize **the story point.
* To highlight a key takeaway for your viewers, drag a text object over to the story worksheet and type your comment.
* To further highlight the main idea of this story point, you can change a filter or sort on a field in the view, then **save **your changes by clicking **Update **above the navigator box.

how to embed views onto Web pages

You can embed interactive Tableau views and dashboards into web pages, blogs, wiki pages, web applications, and intranet portals. Embedded views update as the underlying data changes, or as their workbooks are updated on Tableau Server. Embedded views follow the same licensing and permission restrictions used on Tableau Server. That is, to see a Tableau view that’s embedded in a web page, the person accessing the view must also have an account on Tableau Server.

Alternatively, if your organization uses a core-based license on Tableau Server, a Guest account is available. This allows people in your organization to view and interact with Tableau views embedded in web pages without having to sign in to the server. Contact your server or site administrator to find out if the Guest user is enabled for the site you publish to.

You can do the following to embed views and adjust their default appearance:

* Get the embed code provided with a view: The Share button at the top of each view includes embedded code that you can copy and paste into your webpage. (The Share button doesn’t appear in embedded views if you change the showShareOptions parameter to false in the code.)
* Customize the embed code: You can customize the embed code using parameters that control the toolbar, tabs, and more. For more information, see Parameters for Embed Code.
* Use the Tableau JavaScript API: Web developers can use Tableau JavaScript objects in web applications. To get access to the API, documentation, code examples, and the Tableau developer community, see the Tableau Developer Portal.

# Data Analyst Interview Questions: Puzzles

The analytics industry predominantly relies on professionals who not only excel in various Data Analyzing tools available in the market but also on those professionals who have excellent problem-solving skills. The most important skill that you need to possess is the approach to the problem. Oh yes, your approach should also be in such a way that you should be able to explain to the interviewer.

There are 3 mislabeled jars with Black and White balls in the first and the second jar respectively. The third jar contains a mixture of white and black balls. Now, you can pick as many balls as required to label each jar correctly.
Tell the minimum number of balls to be picked up in this process of labeling the jars.

If you notice the condition in the question, you will observe that there is a circular misplacement. By which I mean that, if Black is wrongly labeled as Black, Black cannot be labeled as White. So, it must be named as Back + White. If you consider that all the 3 jars are wrongly placed, that is, Black + White jar contains either the Black balls or the White balls, but not the both. Now, just assume you pick one ball from the Black + White jar and let us assume it to be a Black ball. So, obviously, you will name the jar as Black. However, the jar labeled Black cannot have Black + White. Thus, the third jar left in the process should be labeled Black + White. So, if you just pick up one ball, you can correctly label the jars.

Pumpkin must be equally divided into 8 equal pieces. You can have only 3 cuts.
 How do you think, will you make this possible?

The approach to answering this question is simple. You just must cut the pumpkin horizontally down the center, followed by making 2 other cuts vertically intersecting each other. So, this would give you your 8 equal pieces.

There are 5 lanes on a race track. One needs to find out the 3 fastest horses among the total of 25.
Determine the minimum number of races to be conducted in order to find the fastest three cars.

Now, you can start solving the problem by considering the number of cars racing. Since there are 25 cars racing with 5 lanes, there would be initially 5 races conducted, with each group having 5 cars. Next, a sixth race will be conducted between the winners of the first 5 races to determine the 3 fastest cars(let us say X1, Y1, and Z1).

Now, suppose X1 is the fastest among the three, then that means A1 is the fastest car among the 25 cars racing. But the question is how to find the 2nd and the 3rd fastest? We cannot assume that Y1 and Z1 are 2nd and 3rd since it may happen that the rest cars from the group of X1s’ cars could be faster than Y1 and Z1. So, to determine this a 7th race is conducted between cars Y1, Z1, and the cars from X1’s group(X2, X3), and the second car from Y1’s group Y2.

So, the cars that finish the 1st and 2nd is the 7th race are actually the 2nd and the 3rd fastest cars among all cars.

Consider 10 stacks of 10 coins each, where each coin weighs 10 grams. But, one of the 10 stacks is defective, and this defective stack contains the coins of 9 grams each.
Find the minimum number of weights needed to identify the defective stack.

The solution to this puzzle is very simple. You just must pick 1 coin from the 1st stack, 2 coins from the 2nd stack, 3 coins from the 3rd stack and so on till 10 coins from the 10th stack. So, if you add the number of coins then it would be equal to 55.

So, if none of the coins are defective then the weight would 55*10 = 550 grams.

Yet, if stack 1 turns out to be defective, then the total weight would be 1 less then 550 grams, that is 549 grams. Similarly, if stack 2 was defective then the total weight would be equal to 2 less than 50 grams, that is 548 grams. Similarly, you can find for the other 8 cases.

So, just one measurement is needed to identify the defective stack.

Two buses running towards each other on the same track are moving at a speed of 40km/hr and are separated by 80km. A bird takes it flight from the bus A and flies towards bus B at a constant speed of 100km/hr. Once it reaches bus Y, it turns and starts flying back towards bus X. The bird keeps flying to and forth till both the buses collide.
Find the distance traveled by the bird.

The solution to the above problem can be as follows:

* The velocity of the two buses approaching towards each other = (40 + 40)km/hr
* The time taken for the buses to collide = 80km/hr = 1 hour.
* The total distance traveled by the bird = 100km/hr * 1 hr = 100 km.
So, that’s an end to this article on Data Analyst Interview Questions.