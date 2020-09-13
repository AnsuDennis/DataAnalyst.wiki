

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

Faithful translation of the business problem statement into an analytics problem statement requires understanding the business case for solving this particular problem

Framing the business case as an actionable analytics problem by:
*  Defining the key input and output drivers
*  Surfacing and understanding individual and organizational assumptions
*  Assigning goals to each sub-group affected by the problem
Full and frank review of the approach with the business stakeholders and the analysts to ensure that the problem can be attacked as planned and that a
successful attack will yield the desired business result.

## 1.Reformulate a problem statement as an analytics problem

Your business and operational stakeholders likely could not care less about **how** you and your team are going to solve their problem. They just want it to be solved reliably and deliver the results.The first step is to decode the business problem statement to get to the analytics problem. In simple terms, you are translating the “what” of the business problem into the “how” of
the analytics problem.
1.  What result do we want?
1.  Who will act?
1.  What will they do?
1.  What will change in the organization as a result of the new information
generated?
One formal method of decomposition is quality function deployment (QFD). This is a rigorous process that
maps the translation of requirements from one level to the next, e.g., from the
business level to the first analytics level, from the first analytics level to the second
level, etc.

Kano’s requirements model distinguishes between unexpected
customer delights, known customer requirements, and customer must-haves that
are not explicitly stated.
Often there are business or
operational requirements that
are taken for granted by those
stakeholders that if not surfaced will
result in customer dissatisfaction,
particularly items that come
under the heading of “that’s
the way we always do things.”
stakeholders tend to focus on the “normal requirements,” not the “expected requirements.”. As the analytics professional
charged with translating business requirements into the problem statement, you
really need to probe to make sure that you have the entire appropriate context as
well, including the expected requirements.
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/CAP/KanosRequirementModel.JPG)

## 2.Develop a proposed set of drivers and relationships to inputs

Your input/output functions are strongly related
to your assumptions about what is important about this problem as well as the key
metrics by which you’ll measure the organizational response to the problem.Once you have these inputs and a general sense of their predicted effects, you
have a choice of how to communicate them to the team at large. A simple table is one approach. A black box sketch is another approach.
How you do it isn’t nearly as important as doing it in a way that the people you’re
working with will understand.![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/CAP/blackBox.JPG)
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/CAP/inputTable.JPG)

The idea here is to make
the inputs visible and start getting agreement among the team on the direction
and scale of the relationships to bound the problem and to create the related
hypotheses that you’ll use later to attack the data. A point you’ll want to emphasize
to the team is that these are preliminary assumptions and while your best estimate
is needed, it is still just an estimate and is subject to change depending on what
reality turns out to be. The danger we’re trying to avoid here is what Kahneman
calls “anchoring.” People have a tendency to hang on to views that they’ve seen
and held before, even if they are incorrect. Reminding them that these are initial
and preliminary, rather than finalized views, helps mitigate the anchoring effect.

## 3.State the set of assumptions related to the problem

This is where you set the boundaries of the problem. As you look at your input
drivers, each likely has one or more assumptions embedded in it that needs to be
surfaced and listed. Additionally, some complexities can be trimmed away if their
presumed effect on the answer is less than the effort required to handle them. Common practice assumptions in your
organization also need to be listed and questioned regularly to ensure that they
are either still valid or that the problem statement needs to change to incorporate
changes to them.

## 4.Define key metrics of success

“what is measured, improves”. This ties directly to the business
problem statement, but goes down one level further to the items that comprise the
key success metric.For example, if the business problem is that the organization
wants to increase return on sales from 10% to 12%, you might decompose that a
few different ways.
* One way is to give each business group that goal, or even to
give each group the objective of reaching 13%, figuring that some won’t make it
and on average we’ll be okay
* Another way is to look at your value chain and give
each group a target: cost of goods reduction of five percentage points, general
and administrative reduction of three percentage points, etc.

These metrics need
to be negotiated, published, committed to, and tracked so that your team knows
where you are and what to do next. You 
have to make sure that all facets of the business problem are incorporated in the
metrics. After all, if you don’t say how something will be measured, you don’t know
how you’re doing, and you can’t succeed.

## 5.Obtain stakeholder agreement on the approach

You contact business stakeholders to walk them through your assumptions
and approach and what the final answer will look like to be sure that you really are
answering the business problem.Whether in the form of a formal presentation,
you want your assumptions acknowledged along with the reframing you did from
the business problem, and the key metrics you will be using to mark progress
toward the solution.

But just as importantly, you
must also have an agreement with the people executing the analytics work that
your methods and hypotheses are workable in the time and budget allotted to get
the work done.

The output of this stakeholder agreement will vary by organization, but should
include the budget, timeline, interim milestones (if any), goals, and any known
effort that is excluded as out of scope. The key is to get all the pieces we’ve
noted in this chapter verbally discussed, documented, and visibly agreed to by
all parties.
Translation
of problems from the business domain to the analytics domain, or truly from any given domain to another domain, requires that all parties agree to definitions
and terms, which really does require full and frank discussion. Otherwise, errors
will creep in and what was delivered will miss critical unstated requirements. If
you allow your project to rely on written communication only, you’ve missed the
opportunity to correct misapprehensions when it is still cheap to do so.

# Data (18%–26%)

Without proper data gathering, cleaning, transformation, and loading,
all you have are nice anecdotes. With reliable data sorted usefully, you can actually
solve your problem in a meaningful way.

## 1.Identify and prioritize data needs and resources

Data reduces our uncertainty about the values assigned to variables of interest in the analysis. Analysis typically uses `hard data’, i.e., data that is obtained by scientific observation and measurement (e.g., experimentation). But much of our information is frequently soft, e.g., gleaned from interviews and reflective opinions and preferences. Hence it will be important to convert this soft information into scientific data.

The traditional way in which soft data is converted into hard data is to hypothesize an
artificial individual whose preferences and beliefs can be completely described
with hard data. (In economics, this artificial individual is called the `economic man’
and is viewed as totally rational.). We then determine what hard data would be
required so that this artificial individual’s behavior coincides with that of the actual
individual with soft data. We then solve the analytical problem as if our actual
individual could be described by this artificial individual.

Probably the most successful example of this approach is conjoint measurement
or analysis which posits that the behavior of the actual individual can be described
by an artificial individual whose preferences are described by a utility function. To determine the parameters of
this utility function, individuals are then asked to either specify which, of several
hypothetical alternatives, they prefer or how they would rank different items in
order of preferability. The parameters are then calibrated so as to minimize the
disparity between what the individual actual prefers and what the model predicts
the individual should prefer. Other methods analogous to conjoint have been developed when uncertainty is
involved.
These examples assumed a carefully designed laboratory experiment. Just as a
physical experiment presumes that the physical environment has been prepared
to eliminate contaminating influences, so these laboratory experiments must be
designed to eliminate contaminating influences like ambiguity, reference point
effects, etc.

## 2.Identify means of data collection and acquisition

The focus of this stage is on identifying which kinds of data collection will have
the most favorable impact on the quality of the actions and recommendations
supported by the analysis. An especially useful tool for doing this analysis is the
decision tree.

The final consideration is cost. Since analysts often collect information from the
client’s subject matter experts, it is important to treat the time of these subject
matter experts as precious. If they feel their time is being wasted, then they will
complain to the client who will eventually begin to wonder about the value of
doing your analysis. There are many cases in which an organization chooses a
flawed heuristic over a more sophisticated procedure just because the flawed
heuristic seems to require less painful information collection.
There are also privacy issues. Invasion of privacy can lead to a loss of customer good
will and, in some cases, legal repercussions. And if we are gathering information
that is potentially proprietary intellectual property issues become paramount. The
fact that information technology has made it easier to collect information does not
mean that information collection is costless.

Once you identify the variables on which you should collect data, the next step is
collecting that data. Data collection is analogous to asking certain subjects certain
close-ended questions under certain circumstances. Hence there are five steps
involved in data collection:
1. Determining how to identify subjects (the sample design)
2. Determining how many subjects to identify (the sampling plan)
3. Determining the questions to be asked
4. Determining the possible answers to the question (the granularity of the experiment)
5. Determining a control group

### 1. Determining how to identify subjects (the sample design)
The population of subjects that could be recruited should be identified. It is
common to require random sampling, i.e., to conduct sampling so as to give
each subject an equal chance of being part of the sample.

### 2. Determining how many subjects to identify (the sampling plan)
How many individuals should be sampled? This is typically determined by the
existing amount of uncertainty in the quantity of interest, how much that uncertainty
needs to be reduced to facilitate the making of a decision and the degree to
which an individual’s responses is contaminated with random error. A simple rule
of thumb is that quadrupling the number of individuals sampled reduces the
uncertainty by half.

### 3. Determining the questions to be asked and 4. Determining the possible answers to the question (the granularity of the experiment)
A key issue in designing the experiment is determined the nature of the variable
being assessed.Is the variable categorical - nominal or ordinal, numeric - interval. Questions must be designed with care.
* One can ask YES/NO questions or multiple-choice questions for nominal scales.
* A second approach, semantic differential, has the form allowing ordinal response.
* A third approach, rank-order, asks individuals to rate various factors in order of importance.
* A fourth approach is the simple multiple-choice question.

### 5. Determining a control group
Measurements are typically only meaningful if there is reference to some kind of
underlying standard. Thus in extensive measurement, there is some base unit of
measure. The score of an item is the number of multiples this basic unit required
to create an object that is comparable to the item of interest. By for many nonphysical
cases, there is no meaningful unit of measurement. In these cases, one
creates a benchmark group of units, some smaller than the item of interest and
some larger. The score of an item is the proportion of items in a benchmark group
which the item outranks. When the item is an uncertain quantity, the score of an
item is the probability of the item outranking a randomly chosen item from the
benchmark group. This benchmark group is commonly referred to as a control with
the item’s score being called its effect size.

While some data needs to be created and collected, some data already exists. The
purpose of extraction is to collect all this data from the many sources in which it
appears so that it can eventually be loaded into a common database. In extracting
this data, it is critical to know the data source from which each data element was
taken, i.e., the data must be traceable to its source.

If the results of an analysis
depend critically on the data element, then understanding the validity of this data
element becomes critical. In addition, if there is some change in the clients for the
analysis, it will be important to transition the database to reflect the data sources
which these new clients consider important. This requirement is called traceability
and typically requires careful documentation.

Another increasingly important issue in using existing data sources is privacy.

## 3.Determine how and why to harmonize, rescale, clean and share data

Data cleaning is important and includes:
1. Identifying the range of valid responses for each question and labeling the data field
1. Identifying invalid data responses (e.g., where letters are used where numbers are required)
1. Identifying inconsistent data encodings (e.g., different abbreviations might be used for state)
1. Identifying suspicious data responses (e.g., when physically questionable numbers are put in for a response) Are there outliers that don’t seem to  make sense?
1. Identify suspicious distribution of values (e.g., when one finds that 99% of the respondents in a survey of poor neighborhoods have incomes of more than a million dollars.)
Descriptive statistics can be very helpful in
identifying suspicious distributions. For example, histograms specify the
frequency with which various data response are used. Box and Whisker
charts as well as stem and leaf plots provide compact descriptions of the
variation in the data within a field and help identify outliers. Scatterplots
show how the value of one set of variables depends on another. Summary
statistics like the mean, median, upper and lower fractiles can also be
useful
1. Identify suspicious interrelationships between fields. We first identify
whether there is any correlation between data fields—possibly using factor
analysis or principle component analysis.

key part of data cleaning is determining whether the data makes sense. It
also involves handling null or missing values. There are several possible solutions:
1. Deletion: Dropping the observation containing the missing value
1. Deletion when necessary: Not using the observation in analyses requiring a valid response for the missing item. This approach means that one might have a sample of 1000 people for one kind of analysis and a sample of 950 people for a second kind of analysis.
1. Imputing a value: In other words, we use regression to attempt to predict what the answer to this question would have been—based on the answers the subject gave to other questions.
1. Randomly imputing a value: The problem with imputing a value is that it pretends that we do know the value that the subject filled it for this question. Thus understates our uncertainty about the value (and thus overstates our sample size) which can lead to biases in the analysis. Random imputation in theory reruns the analysis for all possible responses the subject might have given to the question, weighted by the regression-based probability of the subjective giving that response. Efficient algorithms have been developed for doing multiple imputation.

It is important to determine whether important observations (e.g., observations
from a specific group of sub-users) is missing.A field should be created with the data of each observation (a date stamp.) A field
should also be created identifying the data source from which this information
is collection.

While the individual responses come from different data sources, they need
to be placed into a common database (which typically is organized into rows
representing observations and columns representing observed characteristics of
that observation). This requires that all of the data be summarized at a common
level of granularity.

Because different datasets are typically generated with different data architectures
and different programming languages, these languages may use different
standards for encoding information. Thus missing values can be represented by
spaces, the words NA, the words Not/Available, etc.

Before loading the database, it is useful to assess whether certain fields have the
same value across all datasets. If this is the case, then it may be worth deleting
those fields.
The data is then loaded into the common database. Information is typically
normalized so that any given item of information only occurs in the database
exactly once. This is the place to do some final checks on the quality of the data:
* 1. Completeness: Are all the fields of the data complete?
* 2. Correctness: Is the data accurate?
* 3. Consistency: Is the data provided under a given field and for a given concept consistent with the definition of that field and concept?
* 4. Currency: Is the data obsolete?
* 5. Collaborative: Is the data based on one opinion or on a consensus of experts in the relative area?
* 6. Confidential: Is the data secure from unauthorized use by individuals other than the decision maker?
* 7. Clarity: Is the data legible and comprehensible?
* 8. Common Format: Is the data in a format easily used in the application for which it is intended?
* 9. Convenient: Can the data be conveniently and quickly accessed by the intended user in a time-frame that allows for it to be effectively used?
* 10. Cost-effective: Is the cost of collecting and using the data commensurate with its value?

The term data warehouse is generally used to describe:
* 1. A staging area, i.e, the operational data sets from which the information is extracted
* 2. Data integration which is the centralized source where the data is conveniently stored
* 3. Access layers, i.e., multiple OLAP (on-line analytical processing) data marts which store the data in a form which will be easy for the analysis to retrieve

The data mart is organized along a single point of view (e.g., time, product type,
geography) for efficient data retrieval. It allows analysts to
* 1. slice data, i.e., filtering data by picking a specific subset of the data-cube and choosing a single value for one of its dimensions;
* 2. dice data, i.e., grouping data by picking specific values for multiple dimensions;
* 3. drill-down/up, i.e., allow the user to navigate from the most summarized (high-level) to the most detailed (drill-down);
* 4. roll-up, i.e., summarize the data along a dimension (e.g., computing totals or using some other formula);
* 5. pivot, i.e., interchange rows and columns (`rotate the cube’).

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

## 4.Identify ways of discovering relationships in the data

The many ways of understanding data can be organized into nine steps. The
following list from Booz-Allen-Hamilton’ s The Field Guide to Data Science
describes some of the techniques which can be useful in implementing each of
these steps:
1. Filtering
* Filtering can involve using relational algebra projection and selection to add or remove data based on its value.
* Filtering usually involves outlier removal, exponential smoothing and the use of either Gaussian or median filters.
2. Filling in missing data with imputation:
* a. If other observations in the dataset can be used, then values for missing data can be generated using random sampling or Monte Carlo Markov Chain methods.
* b. To avoid using other observations, imputation can be done using the mean, regression models or statistical distributions based on existing observations.
3. Reducing the number of dimensions in the data:
* a. Principle component analysis or factor analysis can help determine whether there is correlation across different dimensions in the data.
* b. For unstructured text data, term frequency-inverse document frequency identifies the importance of a word in some document in a collection by comparing the frequency with which the word appears in the document to the frequency with which the word appears in the collection to which the document belongs.
* c. When data has a variable number of features, feature hashing is an efficient method for creating a fixed number of features which form the indices of an array.
* d. Sensitivity analysis and wrapper methods are typically essential when you don’t know which features of your data are important. Wrapper methods, unlike sensitivity analysis, typically involving identifying a set of features on a small sample and then testing that set on a holdout sample.
* e. Finally self-organizing maps and Bayes nets are helpful in understanding the probability distribution of the data.
4. Extracting features
* a. Duplicate data elements must be corrected with de-duplication methods.
* b. Normalization is required to ensure your data stays within common ranges. This prevents the scales in which data was collected from obscuring the interpretation and analysis of that data.
* c. Format conversion is typically required when data is in binary format.
* d. Fast Fourier Transforms and Discrete wavelet transforms are used for frequency data.
* e. Coordinate transformations are used for geometric data defined over Euclidean.
5. Collecting and summarizing data
* a. Basic statistics (raw counts, means, medians, standard deviations, ranges) are helpful in summarizing data.
* b. Box plots, scatter plots, box and whisker plots provide compact representations of how data is distributed. But when the data can be reasonably described by parametric distributions, distribution fitting are even more efficient ways of summarizing data.
* c. `Baseball card’ aggregation is an effective way of summarizing all the information available on an entity.
6. Adding new information to the data
* a. Annotation is recommended for tracking source information and other user-defined parameters.
* b. Relational algebra rename and feature addition (e.g., geography, technology, weather) can be helpful in processing certain data fields together or in using one field to compute the value of another.
7. Segmenting the data to find natural groupings
* a. Connectivity-Based methods: Hierarchical clustering generates an ordered set of clusters with variable precision.
* b. Centroid–Based methods: When the number of clusters is known, k-means is a popular technique. When the number is unknown, x-means is a useful extension of k-means that both creates clusters and searches for the optimal number of clusters. Canopy clustering is an alternate way of enhancing k-means when the number of clusters is unknown.
* c. Distribution-based methods: Gaussian mixture models, which typically used the expectation-maximization (EM) algorithm, are appropriate if you want any data element’s membership in a segment to be `soft.’
* d. Density-based methods: For non-elliptical clusters, fractal and DB scan are useful.
* e. Graph-Based methods: Such methods, often based on constructing cliques and semi-cliques, are useful when you only have knowledge of how one item is connected to another.
* f. For text data, topic modeling allows for segmentation of the data
8. Determining which variables are important 
* a. When the structure of the data is unknown, tree-based methods are helpful.
* b. If statistical measures of importance are needed, generalized linear models are appropriate. But if statistical measures of importance are not needed, regression with shrinkage (e.g., LASSO, elastic net) and stepwise regression may be preferable.
9. Classifying data into existing groups
* a. If you are unsure of feature importance, neutral nets and random forests are helpful. But if you require a highly transparent model, decision trees (e.g., CART, CHAID) can be preferable.
* b. When the number of data dimensions is less than twenty, k nearest neighbor methods often work. But if you have a large dataset with an unknown classification signal, naïve Bayes may be preferable.
* c. Hidden Markov models are useful in estimating an unobservable state based on observable values.

## 5.Determine the documentation and reporting of findings

Raw data and relationships, while
interesting to analysts, will not hold the attention of your business stakeholders
for long. You will need to tie your findings to the analytics problem and from there
to the business problem.This would need to be communicated clearly to your stakeholders along with a
recommendation. 

## 6.Use data analysis results to refine business and analytics problem statements

Having solid data and relationships allows the first true refinement of your analytics
and business problem, as you now have the ability to go beyond anecdotes of the
situation and describe the situation with some level of mathematical rigor.You may
find at this point that the true constraint of the system isn’t what you thought it was,
and that therefore the analytics problem needs to be reframed around that newly
surfaced constraint. Or you may find that the business problem itself missed a key
facet (interrelationships between customers and purchases, a time-series effect in
the data, or anything else) that needs to be included prior to continuing.

# Methodology (Approach) Selection (12%–18%)
 
## 1. Identify available problem solving approaches (methods)

Almost all analytical models can be classified into one of three categories:
descriptive, predictive, and prescriptive.
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/CAP/analyticalModels.JPG)

Prescriptive methodologies offer solutions that provide specific quantifiable
answers that can be implemented to solve a problem. For example, a linear
programming model is a prescriptive model.The key factor here is to provide new ways to improve certain types of
performance as agreed upon with the customer and documented in the business
and analytics problem statements. Some examples of prescriptive techniques are:
* • Optimization
* ▪▪ Linear programming
* ▪▪ Integer programming
* ▪▪ Nonlinear programming
* ▪▪ Mixed integer programming
* ▪▪ Network optimization
* ▪▪ Dynamic programming
* ▪▪ Metaheuristics
* • Simulation-Optimization
* • Stochastic Optimization
Predictive methodologies include any forecasting models such as time-series
models, for example, moving averages, auto-regression models, etc.The key factor here is to predict future trends and
possibilities.
Some examples of predictive techniques are:
* • Simulation
* ▪▪ Discrete event
* ▪▪ Monte Carlo
* ▪▪ Agent-based modeling
* • Regression
* ▪▪ Logistic
* ▪▪ Linear
* ▪▪ Step-wise
* • Statistical Inferences
* ▪▪ Confidence intervals
* ▪▪ Hypothesis testing
* ▪▪ Analysis of variance
* ▪▪ Design of experiments
* • Classification
* • Clustering
* • Artificial Intelligence (AI)
* • Game Theory
Descriptive methodologies are a collection of models that help describe the
problem situation for further analysis. It can be based on descriptive statistics that
are conveyed through (1) charts and graphs such as histograms, scatter plots, etc.,
and (2) numerical presentations such mean, median, mode, variance, standard
deviations of distributions of data, and cross tabulations.The key factor here is the use of historical data.


## 2. Select software tools
The following are the primary factors that an analyst generally considers to select
an appropriate methodology:
* Time
* Accuracy of the model needed - Some models (and their level of aggregation)
influence the accuracy of the results. If available data are not accurate, using a very accurate
model may be a waste of time.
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
* Staff and resource availability - A staff of statisticians may focus on the use of statistics in their
services; and a staff of operations research professionals may focus on the field
of simulation and optimization in their services. A collaborative and diverse
team is the best way to get around such challenges. 
* Methodology popularity - Some methodologies are well known in the market
and are focused on and sometimes demanded by the customer to be used. It
is the modeler’s responsibility to use the best approach rather than going with
what is popular and demanded.

### Some commonly used methods/models

Here are a few types of analytics methodologies that modeler can
choose to solve a problem: 

* • Discrete event simulation. A simulation methodology that has the following characteristics:
* * ▪▪ Often used to understand bottleneck(s) in systems
* * ▪▪ Handles cases that cannot be handled by queuing theory
* * ▪▪ Often used for multistage processes modeling with variations in their arrivals and service time and utilizing shared resources to perform multiple operations
* • Queuing model. Designed to identify the most efficient pathway to solution; i.e., at a bank it might identify the number of tellers needed to satisfy customers in a particular time frame such as no more than 10 minutes waiting in a queue.
* • Monte Carlo simulation. Characteristics include:
* *  ▪▪ Queuing modeling is not needed
* * ▪▪ Used primarily to estimate dependent variable randomness out of a set of independent variable randomness. This is especially necessary when distributions of the input variables are not necessarily normally distributed and the relationship to estimate the dependent variable is not simple (e.g. additive)
* • Agent-based modeling (ABM). A system modeled (simulated) as a collection of autonomous decision-making entities called agents that are used to discover emergent behavior that is hard to predict without simulating it.
* • System dynamics (SD). A simulation approach used to understanding the interactions of a complex system over time.
* • Game theory. Study of strategic decision-making processes through competition and collaboration.
* • Probabilities. The likelihood of a particular event occurring expressed as a percentage to make decisions under chosen risk or tolerance. Bayesian  and conditional probabilities are widely used in analytics.
* • Economic analysis. Evaluation often used to guide the optimal allocation of scarce resources:
* * ▪▪ IRR (internal rate of return)–discounted rate used in capital budgeting to compare returns on investment opportunities
* * ▪▪ NPV (net present value)–difference between present value of incomeversus outgo
* * ▪▪ FV (future value)–value of a future event or item based on current value that is adjusted by some standard amount, i.e., expected inflation
* * ▪▪ Payback period–period of time after which an expenditure is fully amortized and income begins to accrue in excess of expenses
* • Regression. A class of statistical methodologies used to map dependent variables with independent variables and understand the significance between the variables and their correlations with one another.
* * ▪▪ Linear regression–compares the relationship between a dependent variable and one or more explanatory variables. The variables here are linear; however nonlinear functions can be explored here by scaling input data.
* * ▪▪ Stepwise regression–method of model building that successively adds or deletes variables based on performance.
* * ▪▪ Logistic regression–may also be called logit analysis, is a regression analysis often used to predict the outcome of categorical variables.
* • Statistical inferences:
* * ▪▪ Confidence intervals
* * ▪▪ Hypothesis testing
* • Design of experiments
* • Analysis of variance (ANOVA)
* • Principal component analysis (PCA). Can be used to reduce data dimensionality.
* • Data mining
* • Forecasting
* • Artificial intelligence:
* * ▪▪ Artificial neural networks
* * ▪▪ Fuzzy logic
* * ▪▪ Expert systems
* • Decision trees
* • Optimization
* * ▪▪ Linear programming
* * ▪▪ Integer programming
* * ▪▪ Mixed integer programming
* * ▪▪ Combinatorial optimization
* * ▪▪ Nonlinear programming
* * ▪▪ Constraint programming
* * ▪▪ Response surface methodology (RSM)
* * ▪▪ Metaheuristics
* * ▪▪ Greedy heuristics
* • Markov chain
* • Revenue management (yield management)

Different methodologies target problems at different levels. For example, using
value stream mapping requires more aggregate data compared to a discrete-event
simulation model. A problem can be solved at different levels of aggregation. The lower
the level of aggregation, the more accurate and descriptive the model will be of
the real-life scenario; however, it will be harder to validate and will certainly be
more prone to mistakes. On the other hand, a higher level of aggregation usually
provides faster results that are easier to understand. The general rule of thumb is
to model at the highest level of aggregation possible that will ensure a satisfactory
level of accuracy within the time permitted.Even if you have all the time in the world, the knowledge of all methodologies, and
availability and accuracy of the needed data, it is highly desirable and advisable
to run scenarios on the “back of an envelope”–often referred to as quick and
dirty (Q-n-D). That approach may provide the high level understanding needed
to make a decision quickly to go with certain strategies and/or orient the applied
methodology accordingly.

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

## 3. Model Test approaches (methods)*
Developed models need to be both verified and validated. The verification step
refers to making certain that the model is built the way it was designed and meant
to be.The validation step refers to making certain that the model is representing
real life to a certain level of accuracy. If the modeler realizes that validation
and verification are unachievable, then the modeler needs to consider other
approaches.

To help the testing process, it is advisable to divide data into three portions:
• Building – This portion of data is used to estimate the needed parameters such as slopes in case of regression.
• Testing – This portion of data is used to test the model (verify) that was it was modeled as it was designed.
• Validating – This portion of data is used to test that the model behaves closely to the physical behavior being modeled.

## 4. Select approaches (methods)*

after you test your
models, it makes sense to go with the most accurate model that otherwise complies
with your time and cost constraints.

# Model Building (13%–19%)

The model is the heart of the answer to the business analytics problem. Build it
carefully, test it thoroughly, calibrate it properly, but be willing to tear it down and
start over again to get a truthful answer to the business problem. Good models depend on all previous steps: framing
the business problem; framing the analytics problem; and acquiring, exploring,
and scrubbing the data.

Effective model building requires identifying the relevant inputs and selecting the
model that performs best on holdout or testing data.

## Identify and build effective model structures to help solve the business problem
Once a methodology is determined, it still remains to build the model. Sometimes
this means refining the methodology. Building the models and working the data into an appropriate form require
collaboration among the analyst, the data owner, and the subject matter expert.
The subject matter expert should have a clear vision for the types of characteristics
needed for modeling. Demographics, historical behavior, attitudinal surveys, and
other characteristics should be identified and carefully selected by someone who
understands the business problem. This was likely addressed while framing the
analytics problem statement. The analyst must pay close attention to data quality
requirements for modeling. For example, in some models, data should be equally
spaced, missing values should be handled, variance stabilizing transformations
should be applied, and so on. This is more likely to be addressed at the time of
model building than during data acquisition. The data owner needs to know how
to bring the characteristics together, from potentially disparate sources, to create
the data structure that the analyst requires. Some of this work will be done early in
the project, but much of the data cleaning necessarily occurs at the time of model
development, as each modeling type has its own data obstacles.

You have determined the model type(s) and gathered the appropriate data. The
next step is building and refining the model. Building the model is, for many
analysts, the most enjoyable part of an analytical project. Although it can require a
great deal of work to define a simulation model, thinking through the relationships
and identifying all relevant sources of variability is problem solving at its best.


## 2. Run and evaluate the models 

Model performance can be evaluated in a number of ways. A model can perform
well in describing a phenomenon, predicting a target, or optimizing characteristic
settings for a system. The same model is not likely to be best for all three purposes.
As such, it is necessary to select a model based on metrics that align with what the
model must accomplish.
selecting a champion follows the same method: honest
assessment on a holdout sample of data.
Honest assessment techniques can vary, and might include data splitting, k-fold
cross validation, leave-one-out cross validation, etc.What is critical in honest
assessment is that the observations used to fit the model and estimate parameters
are not the observations that are scored in assessment. The process, conceptually,
is relatively simple. Honest assessment with data splitting on a binary target is
described as follows.
1. Select a large sample of data for modeling. For a binary target, a good practice is to ensure that you have at least 2000 observations in the  smaller of the two target classes.
1. Use a stratified random sampling without replacement to create two data sets with approximately the same proportion of 0 and 1 target levels. The sample need not be equally sized.
1. Fit models and estimate parameters using the training data.
1. Using the assessment statistic you considered previously, score observations in the validation data set. If the model uses stop training, pruning, or model selection with stopping rules, then those selections should always be based on the validation data performance.


Selecting the champion model can be as simple as selecting the model with
the best performance; alternatively, you might select the champion based on a
combination of model performance and interpretability. Some models, such as
neural networks, might not be selected (because of their difficulty in interpreting
the model), but might be used as a benchmark against which other models are
compared.

Not all models are supervised or have data labeled with predefined classes. Some
are unsupervised with unknown class labels for the data.

## 3. Calibrate models and data*

Once your champion model is selected, it is time to improve both the model
and the data approach to refine the model. This may be something as simple
as recognizing that really you need to take into account time series information
as well as household transactions per year and reformulating the data structure
to take that into account. Or you may find that there is a subsegment of your
population that your model really doesn’t measure well and you need to create a
subsidiary model for that subsegment.

## 4. Integrate the models*

model integration is needed when you are bringing a new model into an existing model environment.
Often your model will take outputs from other models, and its output will feed
inputs. Documenting your inputs and outputs in an API (application programming
interface) like schema will help with that integration.

# Deployment (7%–11%)

Deployment is a critical step to make the analytics actionable. Proper preparation
will allow for a smooth deployment that ensures the success of the analytics
efforts. Further information is available from Chapman et al. in the CRISP-DM
methodology.

Deploying the model
involves interacting with the business users who will use the model directly or the
results of the model (e.g., if the model was the basis of a study report). An effective deployment requires careful planning so that all staff involved know
their roles in the deployment, and are trained so they appropriately use and
interpret the results.

Six
Sigma’s define, measure, analyze, improve, control (DMAIC) methodology includes
some of the same concepts as CRISP-DM, especially in the sections on proposed solution,
piloted solution, and sustained solution. CRISP-DM (cross-industry standard process for data mining) has below deployment stage

## 1. Perform business validation of the model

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

## 2. Deliver report with findings; or Objective and 3. Create model, usability, and system requirements for production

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

4. Deliver production model/system*
## 5. Support deployment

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
analytics and the business process. You must identify where in the process the
analytics will be triggered and what data will need to be passed to the analytics
and back to the business process. Then determine the actions in the business
process that should be taken as a result of the analytics.

Periodically survey and interview key stakeholders to see how their day-to-day
interaction with the model is going and how their results have changed since they
started using the model. Pay particular attention to functional areas where the
model is being ignored as irrelevant, as they’ll tell you where key assumptions
either have been already invalidated or will soon become invalidated and use that
as a way to strengthen and update the model.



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

For the model to be trusted it
has to be repeatable, and that means writing down what you and your team did
and how you did it.
Documentation should include at least the following:
* • Key assumptions made about the business context and analytics problem
* • Data sources and data schema
* • Methods used to clean and harmonize the data
* • Model approach and model review artifacts
* • Documentation for any software code written
* • Recommendations for future improvements to the model

## 2. Track model quality

Evaluation criteria should be created up front both in terms of the business results
expected and the accuracy and confidence expected from the model.Some of the
criteria that might be used include:
* • Value of the model in terms of the business.
* • Does the model discover/predict something that is new and useful?
* • Is the model reliable across a wide range of data?
* • Can a “lift” or “gain” graph be constructed to show how well the model is predicting?
* • Check if the model’s predictions on unknown data are as good as the predictions on the data that were used to train or build the model.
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

One of the keys to a successful analytics project or engagement is appropriate
training for the users of the model and its results. the training should ensure that the
users understand the business use of the analytics model and how to interpret the
results. As the analyst, you must also ensure that the users do not conclude more
from the results than the model is capable of producing.

## 5. Evaluate the business benefit of the model over time

evaluating the business benefit allows you to “keep
score” and market your capabilities to the organization at large, helping it grow
and develop by solving business problems that are otherwise insoluble.

# Soft Skills

An analytics professional needs the following:
* • Ability to communicate with a client/employer regarding the framing of an analytics problem.

The job of an analytics professional is to find the deep underlying motives of any
client engagement: he or she is (almost) an analyst in the mode of a psychiatric
worker. Question, question, question until it is clear what the problem is and how
a solution can be attempted.

The analytics professional is
sometimes in the position of reshaping viewpoints. As previously noted, when the
sales of an item decrease and the client says we want to optimize the price, they
may not be amenable to hearing that regardless of price, the item is not valued, or
that their marketing has targeted a customer base unlikely to purchase, or any of
the many other reasons analytics might uncover.

Read Daniel
Pink "To Sell is Human, we’re all salesmen to some degree.

* • Understanding the background of the client/employer regarding its organization and specific industry focus.

Where does the client (for purposes of
brevity we will refer to the client/employer as the client) work within the organization?
Knowing that gives the analyst information. For example, if the client is in the IT
department, he or she will likely want a solution that uses the IT infrastructure to
its full capacity. If the client is in the profit and loss department, he or she will want
a solution that maximizes profit and minimizes loss.


* • Ability to explain the findings of the analytics process in sufficient detail to ensure clear understanding by the client/employer.

The analytics professional is the person at the heart of the analytics process.
That person has an understanding of the entire process from beginning to lifecycle
maintenance. He or she may be engaged to work with a client who is not
versed in the process but has heard that analytics is a wonderful tool to promote
one’s business. It is the job of the analytics professional to ensure that his or her
questions and comments are seen as necessary to the process, not as intrusive and
time wasting.

He or she must
be able to move from very technical fields with associated jargon and acronyms to a less technical field where there is little or no familiarity with specific terminology
related to the analytics process.

