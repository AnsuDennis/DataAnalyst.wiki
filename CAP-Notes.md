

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


5S

workplace organization method promoting efficiency
and effectiveness; five terms based on Japanese
words for: sorting, set in order, systematic cleaning,
standardizing, and sustaining

5 Whys 

iterative process of discovery through repetitively asking
‘why’; used to explore cause and effect relationships
underlying and/or leading to problem

80/20 Rule

Pareto principle: roughly 80% of results come
from 20% of effort

Activity-based
costing

method of assigning costs to products or services on
the resources that they consume

Agent-based
modeling

a class of computation models for simulating actions
and interactions of autonomous agents with a view to
assessing their effects on the system as a whole

Amortization

allocation of cost of an item or items over a time period
such that the actual cost is recovered; often used to
account for capital expenditures

Analytics

scientific process of transforming data into insight for
making better decisions

Analytics professional 

person capable of making actionable decisions through
the analytic process; also a person holding the Certified
Analytics Professional (CAP®) credential


ANCOVA - analysis of covariance
ANOVA - analysis of variance

Artificial Intelligence
(AI)

branch of computer science that studies and develops
intelligent machines and software

Artificial Neural
Networks

computer-based models inspired by animal central
nervous systems

Assemble-to-Order
(ATO)

manufacturing process where products are assembled as
they are ordered; characterized by rapid production and
customization

Assignment problem 

one of the fundamental combinatorial optimization
problems in the branch of optimization or operations
research in mathematics; consists of finding a maximumweight
matching in a weighted bipartite graph

Automation 

use of mechanical means to perform work previously
done by human effort

Average 

sum of a range of values divided by the number of
values to arrive at a value characteristic of the midpoint
of the range; see also, Mean

Batch production 

method of production where components are produced
in groups rather than a continual stream of production;
see also, Continuous production

Benchmarking 

act of comparison against a standard or the behavior of
another in attempt to determine degree of conformity to
standard or behavior

Benchmark problems 

comparison of different algorithms using a large test
set

Bias 

a tendency for or against a thing, person, or group in
a way as to appear unfair; in statistics, data calculated
so that it is systematically different from the population
parameter of interest

Big data 

data sets too voluminous or too unstructured to be
analyzed by traditional means

Box-and-whisker 

plot a simple way of representing statistical data on a plot
in which a rectangle is drawn to represent the second
and third quartiles, usually with a vertical line inside
to indicate the median value. The lower and upper
quartiles are shown as horizontal lines either side of the
rectangle

Branch-and-Bound 

a general algorithm for finding optimal solutions of
various optimization problems; consists of a system
enumeration of all candidate solutions where large
subsets of fruitless candidates are discarded en masse
using upper and lower estimated bounds of the quantity
being optimized

Business analytics
(BA)

refers to the skills, technologies, applications, and
practices for continuous iterative exploration and
investigation of past business performance to gain
insight and drive business planning; can be descriptive,
prescriptive, or predictive; focuses on developing new
insights and understanding of business performance
based on data and statistical methods

Business case 

reasoning underlying and supporting the estimates of
business consequences of an action

Business intelligence
(BI)

a set of methodologies, processes, architectures, and
technologies that transform raw data into meaningful
and useful information

Business Process
Modeling or Mapping
(BPM)

act of representing processes of an enterprise so that the
current process may be analyzed and improved; typically
action performed by business analysis and managers
seeking improved efficiency and quality

Chief Analytics Officer
(CAO)

possible title of one overseeing analytics for a company;
may include mobilizing data, people, and systems
for successful deployment, working with others to
inject analytics into company strategy and decisions,
supervising activities of analytical people, consulting
with internal business functions and units so they may
take advantage of analytics, contracting with external
providers of analytics

Chi-squared
Automated
Interaction
Detection (CHAID)

a technique for performing decision tree analysis
developed by Gordon V. Kass. CHAID is one of several
commonly used techniques for decision trees and
is based upon hypothesis testing using Bonferroni
correction.

Classification 

assortment of items or entities into predetermined
categories


Cleansing AKA cleaning or scrubbing: 

the process of detecting and
correcting (or removing) corrupt or inaccurate records
from a record set, table, or database; may also involve
harmonization of data, and standardization of data

Clustering 

grouping of a set of objects in such a way that objects
in the same group (cluster) are more similar to each
other than to those in other groups or clusters

Combinatorial
optimization

a topic that consists of finding an optimal object from a
finite series of objects; used in applied mathematics and
theoretical computer science

Confidence interval 

a type of interval estimate of a population parameter
used to indicate the reliability of an estimate. It is
an observed interval (i.e., it is calculated from the
observations), in principle different from sample
to sample, that frequently includes the parameter
of interest if the experiment is repeated

Confidence level 

if confidence intervals are constructed across many
separate data analyses of repeated (and possibly
different) experiments, the proportion of such intervals
that contain the true value of the parameter will match
the confidence level

Conjoint analysis 

allows calculation of relative importance of varying
features and attributes to customers

Constraint 

a condition that a solution to an optimization problem
is required by the problem itself to satisfy. There
are several types of constraints—primarily equality
constraints, inequality constraints, and integer
constraints

Constraint
programming

a programming paradigm wherein relations between
variables are stated in the form of constraints

Continuous
production

method of production where components are produced
in a continuous stream; see also, Batch production

Correlation 

a broad class of statistical relationships involving
dependence

Cost of capital 

the cost of funds used for financing a business. Cost
of capital depends on the mode of financing used—it
refers to the cost of equity if the business is financed
solely through equity, or to the cost of debt if it is
financed solely through debt

Cube see OLAP cube

Cumulative density
function

probability that a real-valued random variable X with a
given probability distribution will be found at a value
less than or equal to x; used to specify the distribution of
multivariate random variables

Cutting stock
problem

optimization or integer linear programming problem
arising from applications in industry where high
production problems exist

Data 

(plural form of datum) values of qualitative or
quantitative variables, belonging to a set of items;
represented in a structure, often tabular (represented
by rows and columns), a tree (a set of nodes with
parent-children relationship), or a graph structure (a
set of interconnected nodes); typically the results of
measurements

Data mining 

relatively young and interdisciplinary field of computer
science; the process of discovering new patterns from
large data sets involving methods at the intersection of
artificial intelligence, machine learning, statistics, and
database systems; see also, KDD

Data warehouse 

a central repository of data that is created by integrating
data from one or more disparate sources; used for
reporting and data analysis

Database 

an organized collection of data organized to model
relevant aspects of reality to support processes requiring
this information

Decision tree 

graphic illustration of how data leads to decision when
branches of the tree are followed to their conclusion;
different branches may lead to different decisions

Decision variables 

a decision variable represents a problem entity for
which a choice must be made. For instance, a decision
variable might represent the position of a queen on a
chessboard, for which there are 100 different possibilities
(choices) on a 10x10 chessboard or the start time of an
activity in a scheduling problem. Each possible choice
is represented by a value, hence the set of possible
choices constitutes the domain that is associated with a
variable

Descriptive analytics 

prepares and analyzes historical data to identify
patterns for reporting trends

Design of
experiments

design of any information gathering exercise where
variation is present, whether under the control of the
experimenter or not; see also, Experimental design

Discrete event
simulation

models the operation of a system as a discrete sequence
of events in time; between events, no change in the
system is assumed thus a simulation can move in time
from one event to the next

Dynamic
programming

based on the Principle of Optimality, this was originally
concerned with optimal decisions over time. For
continuous time, it addresses problems in variational
calculus. For discrete time, each period is sometimes
called a stage, and the DP is called a multistage decision
process. Here is the Fundamental Recurrence Equation
for an additive process:
F(t, s) = Opt{r(t, s, x) + aF(t’, s’): x in X(t, s) and s’=T(t,s, x)}

Effective domain 

the domain of a function for which its value is finite

Efficiency 

the comparison of what is actually produced or
performed with what can be achieved with the same
consumption of resources (money, time, labor, etc.). It
is an important factor in determination of productivity

Engagement 

an estimate of the depth of visitor interaction against a
clearly defined set of goals; may be measured through
analytical models

Enterprise resource
planning (ERP)

a cross-functional enterprise system driven by an
integrated suite of software modules that supports the
basic internal business processes of a company

ETL (extract,
transform, load)

refers to three separate functions combined into a single
programming tool. First, the extract function reads data
from a specified source database and extracts a desired
subset of data. Next, the transform function works with
the acquired data—using rules or lookup tables, or
creating combinations with other data—to convert it to
the desired state. Finally, the load function is used to
write the resulting data (either all of the subset or just
the changes) to a target database, which may or may
not previously exist

Experimental design 

in quality management, a written plan that describes the
specifics for conducting an experiment, such as which
conditions, factors, responses, tools, and treatments are
to be included or used; see also, Design of experiments

Expert systems 

a computer program that simulates the judgment and
behavior of a human or an organization that has expert
knowledge and experience in a particular field. Typically,
such a system contains a knowledge base containing
accumulated experience and a set of rules for applying
the knowledge base to each particular situation that is
described to the program

Factor analysis 

a statistical method used to describe variability among
observed, correlated variables in terms of a potentially
lower number of unobserved variables called factors.
Factor analysis searches for such joint variations in
response to unobserved latent variables

Failure Mode and
Effects Analysis
(FMEA)

a systematic, proactive method for evaluating a
process to identify where and how it might fail, and
to assess the relative impact of different failures to
identify the parts of the process that are most in need
of change

Fixed cost 

a cost that is some value, say C, regardless of the level as
long as the level is positive; otherwise the fixed charge
is zero. This is represented by Cv, where v is a binary
variable. When v = 0, the fixed charge is 0; when v = 1,
the fixed charge is C. An example is whether to open
a plant (v = 1) or not (v = 0). To apply this fixed charge
to the non-negative variable x, the constraint x <= Mv
is added to the mathematical program, where M is a
very large value, known to exceed any feasible value
of x. Then, if v = 0 (e.g., not opening the plant that is
needed for x > 0), x = 0 is forced by the upper bound
constraint. If v = 1 (e.g., plant is open), x <= Mv is a
redundant upper bound. Fixed charge problems are
mathematical programs with fixed charges

Forecasting 

the use of historic data to determine the direction of
future trends

Fuzzy logic 

a form of mathematical logic in which truth can
assume a continuum of values between 0 and 1

Game Theory 

in general, a (mathematical) game can be played by
one player, such as a puzzle, but its main connection
with mathematical programming is when there are at
least two players, and they are in conflict. Each player
chooses a strategy that maximizes his payoff. When
there are exactly two players and one player’s loss is the
other’s gain, the game is called zero sum. In this case, a
payoff matrix A is given where Aij is the payoff to player
1, and the loss to player 2, when player 1 uses strategy
i and player 2 uses strategy j. In this representation
each row of A corresponds to a strategy of player 1,
and each column corresponds to a strategy of player 2.
If A is m × n, this means player 1 has m strategies, and
player 2 has n strategies.

Genetic algorithms 

a class of algorithms inspired by the mechanisms of
genetics, which has been applied to global optimization
(especially for combinatorial programs). It requires
the specification of three operations (each is typically
probabilistic) on objects, called “strings”

Global optimal 

refers to mathematical programming without convexity
assumptions, which are NP-hard. In general, there could
be a local optimum that is not a global optimum. Some
authors use this term to imply the stronger condition
there are multiple local optima. Some solution strategies
are given as heuristic search methods (including those
that guarantee global convergence, such as branch
and bound). As a process associated with algorithm
design, some regard this simply as attempts to assure
convergence to a global optimum (unlike a purely
local optimization procedure, like steepest ascent).

Goodness of fit 

degree of assurance or confidence to which the results
of a sample survey or test can be relied upon for making
dependable projections. Described as the degree of
linear correlation of variables, it is computed with the
statistical methods such as chi-square test or coefficient
of determination

Graphical User
Interface (GUI)

a human–computer interface (i.e., a way for humans to
interact with computers) that uses windows, icons, and
menus, and that can be manipulated by a mouse (and
often to a limited extent by a keyboard as well)

Greedy heuristics 

an algorithm that follows the problem-solving heuristic
of making the locally-optimal choice at each stage
with the hope of finding a global optimum

Heuristic 

in mathematical programming, this usually means a
procedure that seeks an optimal solution but does not
guarantee it will find one, even if one exists. It is often
used in contrast to an algorithm, so branch and bound
would not be considered a heuristic in this sense. In
AI, however, a heuristic is an algorithm (with some
guarantees) that uses a heuristic function to estimate
the “cost” of branching from a given node to a leaf
of the search tree (Also, in AI, the usual rules of node
selection in branch and bound can be determined by
the choice of heuristic function: best-first, breadth-first,
or depth-first search)

Histogram 

graphic depiction of data using columns to represent
relative size/importance of data grouping

Hypothesis testing 

the theory, methods, and practice of testing a hypothesis
by comparing it with the null hypothesis. The null
hypothesis is only rejected if its probability falls below
a predetermined significance level, in which case the
hypothesis being tested is said to have that level of
significance

Influence diagram 

depicts structure of decision process and notes the data
needed to make the decision

INFORMS 

the largest professional society in the world for
professionals in the field of operations research (OR),
management science, and analytics

Innovative
Applications in
Analytics Award

award administered by the Analytics Section
of INFORMS to recognize creative and unique
developments, applications, or combinations of
analytical techniques. The prize promotes the
awareness of the value of analytics techniques in
unusual applications, or in creative combination to
provide unique insights and/or business value

Integer program 

the variables are required to be integer-valued.
Historically, this term implied the mathematical program
was otherwise linear, so one often qualifies a nonlinear
integer program versus a linear IP

Integrity 

the measure of the trust that can be placed in the
correctness of the information supplied by a navigation
system

Internal rate of return
(IRR)

the rate of growth that a project or investment is
expected to create, expressed as a percentage, over a
specified term. IRR is, in essence, the theoretical interest
rate earned by the project

KDD

knowledge discovery in databases process;

Knapsack problem 

an integer program of the form, Max{cx: x in Zn+ and ax
<= b}, where a > 0. The original problem models the
maximum value of a knapsack that is limited by volume
or weight (b), where x_j = number of items of type j put
into the knapsack at unit return c_j, that uses a_j units
per item

Lead time 

time between the initial phase of a process and the
emergence of results, as between the planning and
completed manufacture of a product

Lean production 

a Japanese approach to management that focuses on
cutting out waste while ensuring quality. This approach
can be applied to all aspects of a business – from
design through production to distribution

Lift/lift 

curve a measure of the effectiveness of a predictive model
calculated as the ratio between the results obtained with
and without the predictive model; lift charts consisting
of lift curve and a baseline are visuals aids for measuring
model performance

Linear program 

opt{cx: Ax = b, x >= 0}. (Other forms of the constraints
are possible, such as Ax <= b.) The standard form
assumes A has full row rank. Computer systems ensure
this by having a logical variable (y) augmented, so the
form appears as Opt{cx: Ax + y = b, L <= (x, y) <=
U} (also allowing general bounds on the variables).
The original variables (x) are called structural. Note
that each logical variable can be a slack, surplus, or
artificial variable, depending on the form of the original
constraint. This computer form also represents a range
constraint with simple bounds on the logical variable.
Some bounds can be infinite (i.e., absent), and a
free variable (logical or structural) is when both of its
bounds are infinite

Little’s Law 

queuing theory where numerator and denominator
are halved so queues are roughly equivalent no matter
how many are in line; the long-term average number of
customers in a stable system L is equal to the long-term
average effective arrival rate, λ, multiplied by the (Palm)
average time a customer spends in the system, W; or
expressed algebraically: L = λW. The relationship is not
influenced by the arrival process distribution, the service
distribution, the service order, or practically anything
else.

Local optimal 

a solution that is optimal (either maximal or minimal)
within a neighboring set of candidate solutions

Logistic regression 

a type of probabilistic classification model [1] used for
predicting the outcome of a categorical dependent
variable (i.e., a class label) based on one or more
predictor variables (features). Logistic regression
can be binomial or multinomial. Binomial or binary
logistic regression deals with situations in which the
observed outcome for a dependent variable can have
only two possible types (for example, “dead” versus
“alive”). Multinomial logistic regression deals with
situations where the outcome can have three or more
possible types (e.g., “better” versus “no change”
versus “worse”)

Machine learning 

an artificial intelligence (AI) discipline geared toward
the technological development of human knowledge.
Machine learning allows computers to handle new
situations via analysis, self-training, observation, and
experience

MANOVA acronym for multivariate analysis of variance for use with
multiple independent variables

