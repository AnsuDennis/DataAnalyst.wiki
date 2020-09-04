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

![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/SAS/newDataset.JPG)
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/SAS/Sumvs+1.JPG)
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/SAS/Sumvs+2.JPG)
# Data Analyst Interview Questions: SQL

![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/SQL/Joins.JPG)
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/SQL/tableEx1.JPG)
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/SQL/tableEx1-OP.JPG)
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/SQL/tableEx2.JPG)
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/SQL/tableEx2-OP.JPG)
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/SQL/tableEx3.JPG)
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/SQL/tableEx3-OP.JPG)
# Data Analyst Interview Questions: Tableau
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Tableau/DualAxis.JPG)
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Tableau/CalculatedField.JPG)
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Tableau/HeatVsTreeMap.JPG)
# Data Analyst Interview Questions: Puzzles
