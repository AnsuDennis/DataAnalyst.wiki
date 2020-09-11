analytical solutions go through a lifecycle from
conception and business justification through data collection, model construction,
and deployment.

Business Problem (Question) Framing(12-18%)
Analytics Problem Framing (14%–20%)
Data (18%–26%)
Methodology (Approach) Selection (12%–18%)

Without proper data gathering, cleaning, transformation, and loading,
all you have are nice anecdotes. With reliable data sorted usefully, you can actually
solve your problem in a meaningful way.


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

Almost all analytical models can be classified into one of three categories:
descriptive, predictive, and prescriptive.
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/CAP/analyticalModels.JPG)

Prescriptive methodologies offer solutions that provide specific quantifiable
answers that can be implemented to solve a problem. For example, a linear
programming model is a prescriptive model.

Predictive methodologies include any forecasting models such as time-series
models, for example, moving averages, auto-regression models, etc.The key factor here is to predict future trends and
possibilities.

Descriptive methodologies are a collection of models that help describe the
problem situation for further analysis. It can be based on descriptive statistics that
are conveyed through (1) charts and graphs such as histograms, scatter plots, etc.,
and (2) numerical presentations such mean, median, mode, variance, standard
deviations of distributions of data, and cross tabulations.The key factor here is the use of historical data.

The following are the primary factors that an analyst generally considers to select
an appropriate methodology:
* Time
* Accuracy of the model needed
* Relevance of the methodology and scope of project - If
a customer is seeking to understand the most influential variables to impact
other ones, then descriptive models would be the most relevant. Predictive
methodologies are the most relevant when the purpose of a project is to
forecast certain behavior. Prescriptive, on the other hand, are most helpful
when there is a need to pinpoint certain decisions to the level of quantifying
the variables that enhance the performance under study.
* Accuracy of the data - Sometimes data level of aggregation and their accuracy
dictate the pool of methodologies to be used. Very accurate methodologies
may not be the best way to go when the accuracy of data is low.
* Data availability and readiness - Sometimes data availability plays a large role
in the selection process.
* Staff and resource availability 
* Methodology popularity - Some methodologies are well known in the market
and are focused on and sometimes demanded by the customer to be used. It
is the modeler’s responsibility to use the best approach rather than going with
what is popular and demanded.


A good analyst will have a tool chest with several different tools
to fit various situations.
Here are software categories from an analytics point of view as we see it:
* • Spreadsheet systems
* • Statistical systems
* • Optimization systems
* • Simulation systems
* • Business intelligence systems
* • Data management systems
* ▪▪ Structured data
* ▪▪ Unstructured data
* • Data integration systems
* • Operating systems such as HADOOP

![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/CAP/comparison.JPG)

Developed models need to be both verified and validated. The verification step
refers to making certain that the model is built the way it was designed and meant
to be.

To help the testing process, it is advisable to divide data into three portions:
• Building – This portion of data is used to estimate the needed parameters such as slopes in case of regression.
• Testing – This portion of data is used to test the model (verify) that was it was modeled as it was designed.
• Validating – This portion of data is used to test that the model behaves closely to the physical behavior being modeled.


# Model Building (13%–19%)

Model building is at the heart of any analytical effort; it is the climax of the analytics
problem framing activities. Good models depend on all previous steps: framing
the business problem; framing the analytics problem; and acquiring, exploring,
and scrubbing the data.

Effective model building requires identifying the relevant inputs and selecting the
model that performs best on holdout or testing data.

## Identify and build effective model structures to help solve the business problem
## Run and evaluate the models
## Calibrate models and data*
## Integrate the models*


# Deployment (7%–11%)


# Model Life Cycle Management (4%–8%)