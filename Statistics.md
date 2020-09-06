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
* * Nominal variables variables are like the categories. For example car brands like Mercedes BMW or Audi or the four seasons, winter, spring and summer and autumn. They aren't numbers and cannot be ordered. 
* * Ordinal data on the other hand consists of groups in categories which follow a strict order. For example rating lunch as disgusting, unappetising, neutral, tasty and delicious. Although we have words and not numbers, it is obvious that these preferences are ordered from negative to positive.
* Quantitative data can be interval and ratio 
* * Interval can not represent a ratio of things and doesn't have a true zero.Temperature is the most common example of an interval variable.Due to the fact that zero degrees Celsius and zero degrees Fahrenheit are not true zeros. These scales were artificially created by humans for convenience. 
* * Ratios have a true zero. Most things we observe in the real world are ratios. Their name comes from the fact that they can represent ratios of things. Other examples are number of objects and in general distance and time. 
Finally numbers like 2, 3, 10, 10.5 etc. can be both interval or ratio based on the context .

![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/RepresentationOfCategorical.png)
* frequency distribution - has two columns : the category and the corresponding frequency
* bar chart also known as column chart - the vertical axis shows the number of units sold/frequency while each bar represents a different category indicated on the horizontal axis. 
* pie chart - In order to build pie chart, we need to calculate what percentage of the total each frequency represents in statistics. This is known as relative frequency. All relative frequencies add up to 100 percent. pie charts are especially useful when we want to not only compare items among each other but also see their share of the total. 
* Pareto diagram - Pareto diagram is nothing more than a special type of bar chart where categories are shown in descending order of frequency. Once you order the category by frequency draw a bar chart followed by curve on the same graph showing the cumulative frequency. The cumulative frequency is the sum of the relative frequencies. It starts as the frequency of the first brand and then we add the second the third and so on until it finishes at 100 percent. 
At each of its vertices it shows the subtotal of the categories to its left. As you could see the Pareto diagram combines the strong sides of the bar and the pie chart. It is easy to compare the data both between categories and as a part of the total. It is designed to show how subtotals change with each additional category and provide us with a better understanding of our data 

How to create graphs and tables for categorical variables 

**Frequency distribution table** - when we deal with numerical variables it makes much more sense to group the data into intervals
and then find the corresponding frequencies.
In this way we make a summary of the data that allows for a meaningful visual representation.
Generally statisticians prefer working with groups of data that contain five to 20 intervals. However this varies from case to case and the correct choice of intervals largely depends on the amount of data we are working with in our example. The simple formula that we use is as follows.
The interval with is equal to the largest number minus the smallest number divided by the number of desired intervals. Here (100 - 1)/5 = 19.5 ~ 20. So interval will be 1 to 21, 21 to 41, 41 to 61, 61 to 81 and 81 to 101 

interval = largest number - smallest number
           ________________________________
              number of desired intervals   

![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/FreqDistTable.JPG)
The relative frequency is the frequency of a given interval as part of the total. 

relative frequency =     frequency 
                     _________________
                      total frequency 
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/RelativeFreq.JPG)      

1. Histogram - The most common graph used to represent numerical data is the histogram. the horizontal axis represent the numerical data and height equal to the frequency. Sometimes it is useful to plot the intervals against the relative rather than the absolute frequency as you can see the histogram looks the same visually but gives different information to the audience. relative frequency is made up of percentages. 
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/Histogram.JPG)
2. Cross tables and scatter plots -  

* The most common way to represent categorical variables are using cross tables or as some statisticians call them contingency
tables.
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/crossTable.JPG)
We can easily compare asset holdings for a specific investor or among investors.
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/sideBySideBarChart.JPG)

* scatterplot is used in representing two numerical variables.Scatterplot usually represent lots and lots of observations.
When interpreting a scatterplot a statistician is not expected to look into single data points.
He will be much more interested in getting the main idea of how the data is distributed like uptrend, outliers .

Three measures of central tendency
* mean (population - μ and sample - x̄) : It is simple average. We can find the mean of a data set by adding up all of its components and then dividing them by their number. The mean is the most common measure of central tendency but it has a huge downside. It is easily effected by outliers.
* median : It is basically the middle number in an ordered dataset. In order to calculate the median we have to order our data in ascending order the median of the data set is the number at position and plus 1 divided by 2 in the ordered list, where n is the number of observations. 
* mode : It is the value that occurs most often. In general you often have multiple modes usually two or three modes are tolerable. But more than that would defeat the purpose of finding a mode.
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/Statistics/MeanMedianMode.JPG)

skewness

The most commonly used tool to measure asymmetry is skewness. skewness indicates whether the observations in a dataset are concentrated on one side.

