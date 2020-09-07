The first step of every statistical analysis you perform is determine whether the data you are dealing with is a population or a sample

A population is the collection of all items of interest to our study and is usually denoted with an upper case N the numbers we've obtained when using a population are called parameters.

A sample is a subset of the population and is denoted with a lowercase n and the numbers we've obtained when working with the sample are called statistics. 

Populations are hard to define and hard to observe in real life whereas a sample however is much easier to gather. It is less time consuming and less costly. Time and resources are the main reasons we prefer drawing samples compared to analyzing an entire population.  

Since the statistical tests are usually based on sample data samples are key to accuracy statistical insights. 

They have two defining characteristics.
* Randomness - a random sample is collected when each member of the sample is chosen from the population strictly by chance.
* Representativeness - a representative sample is a subset of the population that accurately reflects the members of the entire population. 
A sample must be both random and representative for an insight to be precise


how to draw a sample that is both random and representative. - Well the safest way would be to get access to the student database and contact individuals in a random manner.

different types of variables require different types of statistical and visualization approaches.
Therefore to be able to classify the data you are working with is key.

We can classify data in two main ways based on its type and on its measurement level.

Based on the types of data we can have categorical and numerical data.
* Categorical data describes categories or groups. One example is car brands like Mercedes BMW and Audi another is answers to "Yes"/"No" questions
* Numbers is further divided into two subsets 
* * discrete - discrete data can usually be counted in a finite matter. A good example would be the number of children that you want to have. grades, money & number of objects are other examples
* * continuous - continuous data is infinite and impossible to count. For examples your weight can vary by incomprehensibly small amounts and is continuous. Distance, height, area and time are other examples

Based on the levels of measurement we can have qualitative and quantitative data.
* Qualitative data can be nominal or ordinal 
* * Nominal variables represents categories that cannot be put in any order. For example car brands like Mercedes BMW or Audi or the four seasons, winter, spring and summer and autumn. They aren't numbers and cannot be ordered. 
* * Ordinal data on the other hand represents categories that follow a strict order. For example rating lunch as disgusting, unappetising, neutral, tasty and delicious. Although we have words and not numbers, it is obvious that these preferences are ordered from negative to positive.
* Quantitative data can be interval and ratio 
* * Interval represent numbers which doesn't have a true zero.Temperature is the most common example of an interval variable.Due to the fact that zero degrees Celsius and zero degrees Fahrenheit are not true zeros. These scales were artificially created by humans for convenience. 
* * Ratios represent numbers which have a true zero. Most things we observe in the real world are ratios. Their name comes from the fact that they can represent ratios of things. Other examples are number of objects and in general distance and time. degrees Kelvin is also considered ratio as it has true zero.   
Finally numbers like 2, 3, 10, 10.5 etc. can be both interval or ratio based on the context .

![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/RepresentationOfCategorical.png)
* Frequency distribution - Frequency distribution tables show the category and its corresponding absolute frequency.
- In Excel, we can either hard code the frequencies or count them with a count function. This will come up later on.
Total formula: =SUM()
* bar chart - Bar charts are very common. Each bar represents a category. On the y-axis we have the absolute frequency.
- Bar charts are also called clustered column charts in Excel. Choose your data, Insert -> Charts -> Clustered column or Bar chart.
* pie chart - In order to build pie chart, we need to calculate what percentage of the total each frequency represents in statistics. This is known as relative frequency. All relative frequencies add up to 100 percent. 
Pie charts are especially useful when we want to not only compare items among each other but also see their share of the total. Pie charts are used when we want to see the share of an item as a part of the total. Market share is almost always represented with a pie chart.
- In excel, Pie charts are created in the following way: Choose your data, Insert -> Charts -> Pie chart
* Pareto diagram - The Pareto diagram is a special type of bar chart where the categories are shown in descending order of frequency, and a separate curve shows the cumulative frequency.

The cumulative frequency is the sum of the relative frequencies. It starts as the frequency of the first brand and then we add the second the third and so on until it finishes at 100 percent. 
At each of its vertices it shows the subtotal of the categories to its left. As you could see the Pareto diagram combines the strong sides of the bar and the pie chart. It is easy to compare the data both between categories and as a part of the total. It is designed to show how subtotals change with each additional category and provide us with a better understanding of our data 

Creating Pareto diagrams in Excel:

1. Order the data in your frequency distribution table in descending order.
1. Create a bar chart.
1. Add a column in your frequency distribution table that measures the cumulative frequency.
1. Select the plot area of the chart in Excel and Right click.
1. Choose Select series.
1. Click Add
1. Series name doesn’t matter. You can put ‘Line’
1. For Series values choose the cells that refer to the cumulative frequency.
1. Click OK. You should see two side-by-side bars.
1. Select the plot area of the chart and Right click.
1. Choose Change Chart Type.
1. Select Combo.
1. Choose the type of representation from the dropdown list. Your initial categories should be ‘Clustered Column’. Change the second series, that you called ‘Line’, to ‘Line’.
1. Done.

Numerical variables. Frequency distribution table and histogram

**Frequency distribution table** - 
Frequency distribution tables for numerical variables are different than the ones for categorical. When we deal with numerical variables it makes much more sense to group the data into intervals and then find the corresponding frequencies. In this way we make a summary of the data that allows for a meaningful visual representation. Generally statisticians prefer working with groups of data that contain five to 20 intervals. However this varies from case to case and the correct choice of intervals largely depends on the amount of data we are working with in our example. The simple formula that we use is as follows. Here (100 - 1)/5 = 19.5 ~ 20. So interval will be 1 to 21, 21 to 41, 41 to 61, 61 to 81 and 81 to 101 

interval width = (largest number - smallest number) / number of desired intervals   

![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/FreqDistTable.JPG)
The tables show the interval, the absolute frequency and sometimes it is useful to also include the relative (and cumulative) frequencies.The relative frequency is the frequency of a given interval as part of the total. 

relative frequency =     frequency / total frequency 
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/RelativeFreq.JPG)     

**Histogram** - 
The most common graph used to represent numerical data is the histogram. the horizontal axis represent the numerical data and height equal to the frequency. Each bar has width equal to the width of the interval. The bars are touching as there is continuation between intervals: where one ends -> the other begins.
Sometimes it is useful to plot the intervals against the relative rather than the absolute frequency as you can see the histogram looks the same visually but gives different information to the audience. relative frequency is made up of percentages. 
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/Histogram.JPG)

Creating the frequency distribution table in Excel

1. Decide on the number of intervals you would like to use
1. Find the interval width (using a the formula above)
1. Start your 1 st interval at the lowest value in your dataset
1. Finish your 1 st interval at the lowest value + the interval width.(= start_interval_cell + interval_width_cell)
1. Start your 2 nd interval where the 1 st stops (that's a formula as well - just make the starting cell of interval 2 = the ending of interval 1)
1. Continue in this way until you have created the desired number of intervals
1. Count the absolute frequencies using the following COUNTIF formula 
=COUNTIF( dataset_range ,">=“&interval start) - COUNTIF( dataset_range ,">“&interval end)
1. In order to calculate the relative frequencies, use the following formula =absolute_frequency_cell / number_of_observations
1. In order to calculate the cumulative frequencies
* The first cumulative frequency is equal to the relative frequency
* Each consecutive cumulative frequency = previous cumulative frequency + the respective relative frequency
 
Creating a histogram in Excel

1. Choose your data
1. **Insert -> Charts -> Histogram**
1. To change the number of bins (intervals) 
* Select the x axis
* Click **Chart Tools -> Format -> Axis options**
* You can select the bin width (interval width), number of bins, etc

Graphs and tables for relationships between variables. 

1. Cross tables  

Cross tables (or contingency tables) are used to represent categorical variables. One set of categories is labeling the rows and another is labeling the columns. We then fill in the table with the applicable data. It is a good idea to calculate the totals. Sometimes, these tables are constructed with the relative frequencies as shown in the table below:

![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/crossTable.JPG)
We can easily compare asset holdings for a specific investor or among investors.
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/sideBySideBarChart.JPG)
A common way to represent the data from a cross table is by using a side-by-side bar chart

Creating a side-by-side chart in Excel

* Choose your data.
* **Insert -> Charts -> Clustered Column**
Selecting more than one series groups of data will automatically prompt Excel to create a side-by-side bar (column) chart

2. Scatterplot 

When we want to represent two numerical variables on the same graph, we usually use a scatter plot. Scatter plots are useful especially later on, when we talk about regression analysis, as they help us detect patterns (linearity, homoscedasticity). Scatter plots usually represent lots and lots of data. Typically, we are not interested in single observations, but rather in the structure of the dataset. more interested in getting the main idea of how the data is distributed like uptrend, outliers.

A scatter plot that looks in the following way(down) represents data that **doesn’t have a pattern**. Completely vertical 'forms' show no association Conversely, the plot above shows a linear pattern, meaning that the observations move together.
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/scatterPlot.JPG)

Creating a scatter plot in Excel

1. Choose the two datasets you want to plot
1. **Insert -> Charts -> Scatter**

Three measures of central tendency

![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/MeanMedianMode1.JPG)
* mean (population - μ and sample - x̄) : It is simple average. We can find the mean of a data set by adding up all of its components and then dividing them by their number. The mean is the most common measure of central tendency but it has a huge downside. It is easily effected by outliers.
* median : It is basically the middle number in an ordered dataset. In order to calculate the median we have to order our data in ascending order the median of the data set is the number at position and plus 1 divided by 2 in the ordered list, where n is the number of observations. 
* mode : It is the value that occurs most often. In general you often have multiple modes usually two or three modes are tolerable. But more than that would defeat the purpose of finding a mode.
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/MeanMedianMode.JPG)

Skewness

![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/Skewness.JPG)

Skewness is a measure of asymmetry that indicates whether the observations in a dataset are concentrated on one side.

* Right(positive) skewness looks like the one in the graph. It means that the **outliers **are to the right (long tail to the right)
* Left(negative) skewness means that the outliers are to the left

Usually,you will use software to calculate skewness 
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/SkewnessFormula.JPG)

Calculating skewness in Excel **=SKEW()**

Variance and standard deviation

Variance and standard deviation measure the dispersion of a set of data points around its mean value. 
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/StdDeviation.JPG)

There are different formulas for population and sample variance standard deviation. This is due to the fact that the sample formulas are the unbiased estimators of the population formulas
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/StdDeviationFormula.JPG)

Calculating variance in Excel:

Sample variance ::=**VAR.S()**
Population variance ::=**VAR.P()**
Sample standard deviation **STDEV.S()**
Population standard deviation ::=**STDEV.P()**

Covariance and correlation

![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/CovariancevsCorrelation.JPG)

Distributions

Inferential statistics refers to methods that rely on probability theory and distributions in particular to predict population values based on sample data. A distribution is a function that shows the possible values for a variable and how often they occur.
In probability theory and statistics, a probability distribution is a mathematical function that, stated in simple terms, can be thought of as providing the probabilities of occurrence of different possible outcomes in an experiment. In statistics, when we talk about distributions we usually mean probability distributions. 

Examples
Normal distribution, Student’s T distribution, Poisson distribution, Uniform distribution, Binomial distribution

It is a common mistake to believe that the distribution is the graph. In fact the distribution is the ‘rule' that determines how values are positioned in relation to each other. Very often, we use a graph to visualize the data. Since different distributions have a particular graphical representation, statisticians like to plot them
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/Distribution.JPG)

The Normal Distribution

![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/normalDistribution.JPG)

Controlling for the standard deviation

Keeping the standard deviation constant, the graph of a normal distribution with:
* a smaller mean would look in the same way, but be situated to the left (in gray)
* a larger mean would look in the same way, but be situated to the right (in red)
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/normalDistributionCtrlStd.JPG)

Controlling for the mean

Keeping the mean constant, a normal distribution with:
* a smaller standard deviation would be situated in the same spot, but have a higher peak and thinner tails (in red)
* a larger standard deviation would be situated in the same spot, but have a lower peak and fatter tails (in gray)
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/normalDistributionCtrlMean.JPG)

The Standard Normal Distribution

![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/StdNormalDistribution.JPG)

The Central Limit Theorem

The Central Limit Theorem (CLT) is one of the greatest statistical insights. It states that no matter the underlying distribution of the dataset, the sampling distribution of the means would approximate a normal distribution. Moreover, the mean of the sampling distribution would be equal to the mean of the original distribution and the variance would be n times smaller, where n is the size of the samples. The CLT applies whenever we have a sum or an average of many variables (e g sum of rolled numbers when rolling dice).
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/CentralLmtTheorem.JPG)

Estimators and Estimates

![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/estimates&Params.JPG)

Confidence Intervals and the Margin of Error

![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/confidenceInterval.JPG)

Student’s T Distribution

![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/StudentsT.JPG)

Formulas for Confidence Intervals

![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/confidenceIntervalFormula.JPG)

Scientific method

The ‘scientific method’ is a procedure that has characterized natural science since the 17 th century. It consists in systematic observation, measurement, experiment, and the formulation, testing and modification of hypotheses. Since then we’ve evolved to the point where most people and especially professionals realize that pure observation can be deceiving. Therefore, business decisions are increasingly driven by data. That’s also the purpose of data science.

While we don’t ‘name' the scientific method in the videos, that’s the underlying idea. There are several steps you would follow to reach a data driven decision (pictured)
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/dataDrivenDecision.JPG)

Hypotheses

![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/hypothesis.JPG)

A hypothesis is “an idea that can be tested”. 
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/hypothesisExample.JPG)

Decisions you can take

When testing, there are two decisions that can be made: to accept the null hypothesis or to reject the null hypothesis
* To accept the null means that there isn’t enough data to support the change or the innovation brought by the alternative
* To reject the null means that there is enough statistical evidence that the status quo is not representative of the truth

Given a two tailed test:

Graphically, the tails of the distribution show when we reject the null hypothesis (‘rejection region’)
Everything which remains in the middle is the ‘acceptance region’
The rationale is: if the observed statistic is too far away from 0 (depending on the significance level), we reject the null. Otherwise, we accept it.

Different ways of reporting the result

**Accept**
At x% significance, we accept the null hypothesis
At x% significance, A is not significantly different from B
At x% significance, there is not enough statistical evidence that...
At x% significance, we cannot reject the null hypothesis

**Reject**
At x% significance, we reject the null hypothesis
At x% significance, A is significantly different from B
At x% significance, there is enough statistical evidence...
At x% significance, we cannot say that *restate the null*

Level of significance and types of tests

![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/HypothesisLevelofSig.JPG)

Statistical errors (Type I Error and Type II Error)

![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/HypothesisLevelofError.JPG)
The probability of committing Type I error (False positive) is equal to the significance level α.
The probability of committing Type II error (False negative) is equal to the beta β and is called ‘power of the test’.

P-value

![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/pValue.JPG)
Should you need to calculate a p value ‘manually‘ we suggest using an online p value calculator

Formulae for Hypothesis Testing

![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/HypothesisFormula.JPG)

What is linear regression?

Regression analysis is one of the most widely used methods for prediction. Linear regression is probably the most fundamental machine learning method out there and a starting point for the advanced analytical learning path of every aspiring data scientist.

A linear regression is a linear approximation of a causal relationship between two or more variables. Regression models are highly valuable, as they are one of the most common ways to make inferences and predictions. Apart from this, regression analysis is also employed to determine and assess factors that affect a certain outcome in a meaningful way.
As many other statistical techniques, regression models help us make predictions about the population based on sample data.

Get **sample **data > Design a model > Make predictions about the whole **population **

![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/linearRegression.JPG)
As many other statistical techniques, regression models help us make predictions about the population based on sample data.

Geometrical representation of linear regression

![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/linearRegressionGraph.JPG)
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/CorelationvsRegression.JPG)

Summary table and important regression metrics
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/regressionMetrics.JPG)

OLS assumptions

OLS(ordinary least squares) is one of the most common methods for estimating the linear regression equation. However, its simplicity implies that it cannot be always used. Therefore, all OLS regression assumptions should be met before we can rely on this method of estimation.
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/OLS.JPG)

Other methods for finding the regression line

OLS (ordinary least squares) is just the beginning. OLS is the simplest, although often sufficient method to estimate the regression line. In fact, there are more complex methods that are more appropriate for certain datasets and problems.
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/Others.JPG)