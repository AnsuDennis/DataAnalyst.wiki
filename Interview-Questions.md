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



# Data Analyst Interview Questions: Statistics
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/NormalDist.JPG)
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/Seasonality.JPG)
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/tValue.JPG)
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/Bayesian1.JPG)
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/Bayesian2.JPG)
# Data Analyst Interview Questions: SAS
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/SAS/InterleavingSAS.JPG)
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/SAS/SASQuery1.JPG)
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/SAS/DoLoop.JPG)
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/SAS/DoIndex.JPG)
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/SAS/DoWhile.JPG)
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/SAS/DoUntil.JPG)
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
