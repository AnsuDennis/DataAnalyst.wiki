

# Business Problem (Question) Framing(12-18%)

Although business problem framing is not the analytical heart of an analytics project, it is probably the most important because it sets the expectations and limitations of the project.

## 1. Receive and refine the problem statement

A business problem statement generally starts by describing a business opportunity or threat, or an issue in broad terms. Clients will tend to report what they are experiencing as problems using their own language and key terms. One popular way to frame a business opportunity or problem is to obtain reliable information on the five W’s: who, what, where, when, and why.

* Who: are the stakeholders who satisfy one or more of the following with respect to the project: funding, using, creating, or affected by the project’s outcome.
* What: problem/function is the project meant to solve/perform?
* Where: does the problem occur? Or where does the function need to be performed? Are the physical and spatial characteristics articulated?
* When: does the problem occur, or function need to be performed? When does the project need to be completed?
* Why: does the problem occur, or function need to occur?

## 2. Identify stakeholders

Stakeholders are anyone affected by the project, not just those in the initial meetings, and they may have different levels of input or involvement during the project. A stakeholder analysis helps identify the following:
*  The interests of all stakeholders, who may affect or be affected by the project, along with their constraints.
*  Potential issues that could disrupt the project.
*  Key people for information distribution during execution phase.
*  Groups that should be encouraged to participate in different stages of the project.
*  Communication planning and stakeholder management strategies during the project planning phase.
*  Ways to reduce potential negative impacts and manage negative stakeholders.

## 3. Determine whether the problem is amenable to an analytics solution

Before more time and money is spent on solving the problem, it is time to figure
out if this problem is likely to have an analytics solution. First of all, does the answer
and the change process to get there lie within the organization’s control? Second,
does the requisite data exist or can it be obtained? Third, can the likely problem be
solved and/or modeled? Last, but perhaps most importantly, can the organization
accept and deploy the answer?

The problem may not be amenable to an analytics
solution because of the characteristics of the problem or the limitations of the
analytic tools/methods available. The problem statement could be reassessed to
make it amenable to the available analytic tools/methods, or if this is not possible,
the project deemed not feasible.

## 4. Refine the problem statement and delineate constraints

After the initial analysis, it may be necessary to refine the problem statement to
make it more accurate, more appropriate to the stakeholders, or more amenable to
available analytic tools/methods. As part of this process, it will become necessary
to define what constraints the project will operate under. These constraints could
be analytical, financial, or political in nature.

In some case the problem may need to be restated with fewer constraints and/or a less complex objective function. This may cause the problem statement to be updated to make sure that the approach will satisfy - just to name a few of the potential constraints - desired accuracy and repeatability, program cost, timeframe, and number of stakeholders impacted, either positively or negatively.

## 5. Define an initial set of business benefits

With the problem statement set, it is now possible to define the initial set of business benefits. These benefits may be determined quantitatively or qualitatively. If quantitative, it may be financial (e.g., net present value) or contractual (e.g., service level agreements). This is also known as the business case. At this stage, the problem is a business problem and the objectives are business objectives.

## 6. Obtain stakeholder agreement on the business problem statement

With the problem statement refined and the initial business benefits determined, it is necessary to obtain stakeholder agreement before proceeding further with the project.It may be necessary to repeat this cycle several times. At the end of this process, you will have agreement on the project’s objectives, initial approach, and resources to get there.

# Analytics Problem Framing (14%–20%)

## 1.Reformulate a problem statement as an analytics problem

## 2.Develop a proposed set of drivers and relationships to inputs
## 3.State the set of assumptions related to the problem
## 4.Define key metrics of success
## 5.Obtain stakeholder agreement on the approach

# Data (18%–26%)
# Methodology (Approach) Selection (12%–18%)

Without proper data gathering, cleaning, transformation, and loading,
all you have are nice anecdotes. With reliable data sorted usefully, you can actually
solve your problem in a meaningful way.


# data cleaning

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

An analytical
model must be deployed to be useful to the organization. Deploying the model
involves interacting with the business users who will use the model directly or the
results of the model (e.g., if the model was the basis of a study report).

Six
Sigma’s define, measure, analyze, improve, control (DMAIC) methodology includes
some of the same concepts, especially in the sections on proposed solution,
piloted solution, and sustained solution.

1. Perform business validation of the model

For organizations to accept the
results of the process, those results must be integral and acknowledged as having
integrity, not just being the news that senior management wants to hear.
not all of your stakeholders will need to understand the ins and outs
of the model.
A peer review of the model for technical correctness is strongly
recommended, but beyond that you need to focus on answering the actual
questions that stakeholders have, not just telling them all about how your model is
the best thing since sliced bread. It is also important to communicate the sensitivity
of the model to key assumptions and conditions.

1. Deliver report with findings; or Objective 
1. Create model, usability, and system requirements for production

The
main thing is that the report needs to have a clear message. Either recommend a
course of action or no action and state your reasons.

An executive summary and recommendations for
further action should be at the front, with the supporting details, methodology, and
references for further knowledge in the main body. Be clear about the assumptions
and limitations of your model. Your audience should have enough information to
judge whether the model you have developed meets the needs of the project, or
where future resources should be directed.

Use graphical aids to communicate
findings whenever possible. Well-constructed graphics can simplify results and
uncover patterns that are easily missed in tables. Always consider good graphical
practice.

1. Deliver production model/system*
1. Support deployment

Two key items to consider as a model becomes the basis for an organization taking
action are:
* • Plan the deployment – This task develops a strategy for deployment.
* • Plan monitoring and maintenance – A detailed monitoring plan is needed
to ensure the results are being used correctly and to determine any
problems with the model or data.

Today, most analytics are deployed within an organization’s business processes.
They will receive inputs from the business process, analyze the data in real time,
and produce a result that is fed back into the business process.

Deploying within a business process requires an understanding of both the
analytics and the business process.



# Model Life Cycle Management (4%–8%)

Analytical models will go through a lifecycle from conception and business
justification through the model building and deployment. A good lifecycle process
helps to keep this process orderly, minimizes the cost and efforts of creating and
maintaining the models, and, importantly, provides the business users with clear
roles within the lifecycle.

An effective process requires defining the roles of the various
departments involved and the governance process that will be used to iron out
differences and make decisions.

## 1. Document initial structure
## 2. Track model quality

Evaluation criteria should be created up front both in terms of the business results
expected and the accuracy and confidence expected from the model.
The model should be routinely checked over time and quality parameters recorded.
When the model quality starts to decay, it is time for the next step of recalibrating
the model and rechecking its assumptions.

## 3. Recalibrate and maintain the model*

In the case of data quality problems or minor changes in the business
environment, a simple recalibration of the model, similar to what was done in
the model building phase of partitioning data into training and testing data, and
constructing the parameters will be sufficient to get the model working again.
If there has been a fundamental change in a key assumption or two, however,
then the project needs to be revalidated against the business problem to see if
the overall approach is even still valid. No model lasts forever.

## 4. Support training activities

the training should ensure that the
users understand the business use of the analytics model and how to interpret the
results. As the analyst, you must also ensure that the users do not conclude more
from the results than the model is capable of producing.

## 5. Evaluate the business benefit of the model over time

evaluating the business benefit allows you to “keep
score” and market your capabilities to the organization at large, helping it grow
and develop by solving business problems that are otherwise insoluble.

Soft Skills

An analytics professional needs the following:
* • Ability to communicate with a client/employer regarding the framing of an analytics problem.

The job of an analytics professional is to find the deep underlying motives of any
client engagement: he or she is (almost) an analyst in the mode of a psychiatric
worker. Question, question, question until it is clear what the problem is and how
a solution can be attempted.

* • Understanding the background of the client/employer regarding its organization and specific industry focus.

Where does the client (for purposes of
brevity we will refer to the client/employer as the client) work within the organization?

* • Ability to explain the findings of the analytics process in sufficient detail to ensure clear understanding by the client/employer.

It is the job of the analytics professional to ensure that his or her
questions and comments are seen as necessary to the process, not as intrusive and
time wasting.

