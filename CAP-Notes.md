Business Problem (Question) Framing(12-18%)
Analytics Problem Framing (14%–20%)
Data (18%–26%)
Methodology (Approach) Selection (12%–18%)
Model Building (13%–19%)
Deployment (7%–11%)
Model Life Cycle Management (4%–8%)


data cleaning

key part of data cleaning is determining whether the data makes sense. It
also involves handling null or missing values.There are several possible solutions:

* Deletion: Dropping the observation containing the missing value
* Deletion when necessary: Not using the observation in analyses requiring a valid response for the missing item.
* Imputing a value: Imputation simply means replacing the missing values with an estimate, then analyzing the full data set as if the imputed values were actual observed values. 
* Randomly imputing a value: Random imputation
in theory reruns the analysis for all possible responses the subject might
have given to the question, weighted by the regression-based probability
of the subjective giving that response. Efficient algorithms have been
developed for doing multiple imputation.

The term data warehouse is generally used to describe:
1. A staging area, i.e, the operational data sets from which the information is extracted
2. Data integration which is the centralized source where the data is conveniently stored
3. Access layers, i.e., multiple OLAP (on-line analytical processing) data marts which store the data in a form which will be easy for the analysis to retrieve

The data mart is organized along a single point of view (e.g., time, product type,
geography) for efficient data retrieval. It allows analysts to
1. slice data, i.e., filtering data by picking a specific subset of the data-cube and choosing a single value for one of its dimensions;
2. dice data, i.e., grouping data by picking specific values for multiple dimensions;
3. drill-down/up, i.e., allow the user to navigate from the most summarized (high-level) to the most detailed (drill-down);
4. roll-up, i.e., summarize the data along a dimension (e.g., computing totals or using some other formula);
5. pivot, i.e., interchange rows and columns (`rotate the cube’).

Fact tables are used to record measurements or metrics for specific events at a
fairly granular level of detail. Transaction fact details record facts about specific
events (like sales events), snapshot fact tables record facts at a given point in
time (like account details at month end) and accumulating snapshot tables record
aggregate facts at a given point in time.

Dimension tables have a smaller number
of records compared to fact tables although each record may have a very large
number of attributes. Dimension table includes time dimension tables, geography
dimension table, product dimension table, employee dimension table, and range
dimension tables.

Each dimension is typically ranged into hierarchies, e.g., the geography dimension
might be arranged in stores, cities, states and countries. These hierarchies are often
dynamic, e.g., a firm may redraw its organizational boundaries. In the star schema,
there is often a single fact table with many dimensional tables surrounding it.

