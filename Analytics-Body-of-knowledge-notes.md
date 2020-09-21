Analytics  = general term to represent quantitative approach to organizational decision making

3 categories 
* descriptive
* predictive 
* prescriptive 

Analytics process = continuous cycle 

data > analysis > insights > decision 

2 fundamentally diff approaches to analytics 
* data centric - starts with data. Leverage large amounts of data. Let the data "speak freely" by identifying patterns and revealing implicit(hidden) factor relationships. methodologies employed in this arena(ML,AI and data mining and classification) increase effectiveness with vol of data available. Ex : image classification, speech recognition, autonomous vehicle scene recognition.   
* decision centric - begins with understanding of the decision that needs to b made and what insights would lead to better expected outcomes. Leverage SME & domain knowledge to model explicit variable relationships. Good if we have custom collection of curated data sets. so this approach starts with problem and works backwards. Ex. supply chain optimization, scenario planning, new business model development

its better to combine both the approaches 

Organizations move from descriptive to predictive to prescriptive analytics 

* descriptive(reporting, visualization, data modelling) 
* * reveal & summarize facts abt wht happened in past (or at present) 
* * raw data recorded > cleaned > retrieved > normalized so that entities & relationships can b meaningfully understood 
* * heart of BI 

* predictive (statistical and simulation forecasting, data mining and pattern recognition)
* *  forecast future by relationships amg data inputs and outcomes
* *  need more sophisticated modeling approaches for forecast to make sense 
* *  starting point is data mining to identify meaningful relationships and patterns ex. clustering analysis used to segment cust population 
* *  requires model. Naive model assumes future behaves like past. Next simplest model is trend extrapolation which used past treads to predict future. More sophisticated model include other explanatory variables in addition to time liek for sales include interest rates, unemployment rate & inflation.      
* * classical regression models can fail if several i/p variables r closely correlated (issue known as multi col-linearity)
 
* prescriptive (optimization, system dynamics) 
* * After predicting future make actionable recommendations abt wht the decision maker should do to achieve particular objective( such as to max profit) 
* * automating the process of generating actionable recommendations require higher std for defining causal relationships  
* * typically requires combination of simulation and optimization 


**Over-fitting** - When fitting regression model s/w packages report "R-squared" metric which is measure of how closely model matches data. Analyst often construct many model and select the model with highest "R-squared". this chasing of "R-squared" can lead to over-fitting models which have poor performance when predicting future. So we should divide data to training and test and use only training sample to fit model and test sample to access and compare models after they r fitted. 

**Simulation models** - based on understanding of how some entities behave in isolation and how their interactions lead to consequences under diff scenarios. used to evaluate "what-if" scenarios which is not possible with basic forecasting models.requires effort to calibrate to observed history. Classified to 3 based on what interacts & how interaction occurs 
* discrete event simulation - models s/m using central global mechanism within which entities interact according to centrally specified rules at discrete pts in time(event). Interactions r defined by standardized structures such as queues. eg call center, discrete manufacturing operations analysis 
* agent based simulation- models s/m using autonomous agents (individuals or groups) each with rules of their own for behavior. interactions determined by domain specific rules potentially based on state of agents involved & overall state of system.  overall  system behavior emerges from interaction of agents eg: flight simulation for flock of birds 
* system dynamics - models s/m using stocks and flows. Interactions r defined by feedback loops and control policies. used for agent based simulation and aims to reduce computational and cognitive burden through aggregation. ex : bass diffusion model of the impact of advertising    

Data model - 

Potential sources of data 
* transaction data 
* customer data 
* sensor data - data collected via elec or mech instruments 
* public data - open source data ex census 
* unstructured 
* curated data - data collected for specific purpose with downstream analysis in mind like customer survey, market research exp 
 
Analytics proj works if u have 
* quantitative analytics professionals - well versed with data & appropriate analytic techniques
* SMEs who understand prob domain
* leadership sponsors in business

Steps of Analytics proj 
* framing document - statement of prob 2 solve, scope, o/p 2 b delivered, high level desc of i/p data and analytical framework that will b helpful
* invent & pilot - teams gets sample data, tries variety of methods to analyse it, discuss results of each & settle for feasible approach  based on result, and time & resource constraints
* productionization -  Deliver as a product for business use. Analysts will have to support till clients r ready to take over  
* Deploy to client - train users to load data, run model, present & interpret results without help form analytics who built the s/m  

* analyst should b able to comprehend and understand business as executives do 
* should b able to b present the o/p correctly - 
* * use sentence titles 
* * % instead of numbers 

<include > 

# The Analytics team

Skills 

Quantitative & technical skills - build statistical models, generate visual analytics, define decision making rules, conduct 'what if' analysis or present business dashboard
Business knowledge & design skills - 
data management skills - finding, integrating, cleaning, matching data. SQL 
Relationship & consulting skills 
Coaching and staff development skills 

3 core skills 
Experimental - apply principles of scientific experimentation to their business. 
Numerate - adept in interpretation & use of numeric data 
Data literate - adept at finding, manipulating, managing and interpreting data  


# Solution Methodologies 

problem - situation in need of repair, improvement or replacement. solution is correct answer to the problem   
Methodology is approach - can be microlevel or macrolevel 

## Macro-methodology : 

Comprised of general steps for an analytics project at a high-level proj path and structure. Practitioners can use it as aid to proj planning & activity estimation. within the steps specific micro metho may b identified and planned.  

### Research Heritage

While these may not eliminate prob of false discovery, they can increase the chances of a study being replicated which in turn seem to reduce the prob of false findings. 
 
1. Scientific method 

Solid choice for research-and-discovery-learning analytics proj as well as any engagement that is data exploratory in nature. Oldest, most established, mother of all exploratory methodologies.

General steps of ~ r
* 1.Form the research questions 
* 2.State one or more hypotheses - stating actual statistics that will b estimated & tested.  
* 3.Examine and refine the research question & hypotheses - investigation team 2 tune up the o/p of the above 2 steps 
* 4.Investigate, collect data, and test the hypotheses - actual step of performing exp, collecting & recording obs, and actually testing.  (preparing final data, modeling & obs results)
* 5.Perform analysis and conclude the general result - actual application of the tech to the data & the drawing of general conclusions 

2. IMRAD 
Introduction, Methods, Results and Discussion

### OR/MS Heritage 
1. OR/MS Project Methodology
General steps of ~ r
* 1.Define the problem and collect data 
* 2.Build a model
* 3.Find and develop a solution
* 4.Test(Verify) & Validate
* 5.Disseminate, use or deploy 

### Data Mining Heritage 
1. CRISP - DM
Iterative process
* 1.Business understanding - domain understanding + prob definition step. stating background, defining the business obj, defining data mining goals & defining success criteria also traditional proj planning r included   
* 2. Data Understanding - step 2 judge wht data is available by specifically identifying and describing it and assessing its quality or utility for the proj goals. 
* 3. Data preparation - analyst decide which data 2 use and y. also include data cleansing, reformatting & creating derivative data
* 4.Modeling - in data mining and knowledge discovery models r generally built from data. other steps include articulating the assumtions, assessing the model & fitting parameters. 
* 5. Evaluation - equi to proj verification & validation. 
* 6. Deployment - equi to proj deployment
 
### Software Engineering Heritage 
1. Waterfall Method 
* 1. Requirements - 
* 2. Design - translate requirements to tech plan 
* 3. Implementation 
* 4. Verification - testing 
* 5. Maintenance - support  

2. RAD Method - Rapid application development comprised of data modeling, process modeling, application generation, testing & turnover
3. Incremental Method - analysis,design,cost, test, etc.;analysis,design,cost, test, etc.;analysis,design,cost, test, etc.
4. Spiral Method - customer comm, planning, risk analysis, engineering, construction & release, evaluation 
5. Agile Method - very much like incremental method in that it focus on fast progress with iterative steps

## Micro-methodology : 

Collection of approaches used to apply specific techniques to solve very specific aspects of problem. 2facotrs r significant in how u proceed to solution 
* modeling approach 
* manner in which data are leveraged with respect to model building as well as analysis prior to modeling and using the model

### Exploration, Discovery and Understanding methods 
determne relevant underlying statstical model. Techniques related to descriptive statistical model r core of micro sol metho as 'solving' prob related to an exploration & discovery process involves trying to answer investigational question. formed by wealth & rigor of statistical analysis, it provides tools that r specifically aimed at drawing conclusions in a systematic & fact based way and in getting most out of the data while taking into consideration some of inherent uncertainty of conclusions. 

1. Basic statistics
2. Experimental Design - rely on obs that need to b carefully planned  
3. Sampling and Estimation- collect data with g8 effort 
4. Hypothesis testing
5. Linear regression
6. ANOVA (Analysis of variance) - quintessential approach for understanding data by virtue of how they help analyst organise and explain source of variance and error.
7. MANOVA (Multi-variant Analysis of variance) - extends ANOVA by considering presence of multiple dependent variables at once  

### Data Independent Methods 

Prob statement that characterize this group r one of two forms - experimental (wht if analysis) or prescriptive(wht should i do to optimize) 
for these methods data serve the purpose of creating parameters for the model.  
1. Probability - should use basic ~ techniques following the choice of models that yield descriptions abt the inherent uncertainty of events in s/m. 
2. Stochastic methods - used when there is dynamic aspect of s/m being studies. 
3. Queueing - s/m where waiting in line may occur when there is contention for one or more lmted resources.
4. Monte Carlo Simulation - forms basis for acceptance - rejection method of random variate generation & for estimating performance metrics of a s/m when time advance is not sophisticated. 
5. Discrete Event Simulation - extends the monte carlo techniques by considering advance of time in more sophistical fashion, i.e time flow mechanism & an event calendar that keeps track of discrete events 2 b processed. 
6. Mathematical programming and optimization
-form prescriptive category
- starts from decision 2 b made. feasibility is determined by set of mathe equations or inequalities
a. Linear Programming
b. Non-Linear Programming 
c. Integer Programming 
d. Mixed Integer Programming (MIP)
e. Discrete Optimization
f. Combinatorial Optimization
12. Networks 
13. Decision Analysis

### Data Dependent Methods 
1. General Linear Models 
2. Factor Analysis
3. Clustering
4. Classification
5. Graph based Methods
6. Time Series
7. Neural Networks 


Treatment mean is the ave of obs from an exp with a set of common i/p. Fixed indepenent variable values r treatment

Data cleansing - act of finding and fixing or removing strange or inaccurate data and in some cases adding, enhancing or modifying data to fix incomplete forms. 

# Data Modeling

A model is a abstraction that emphasizes certain aspects of reality to assess or understand the behavior of a system under study.   