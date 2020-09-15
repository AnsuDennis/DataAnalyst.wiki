Program is a sequence of instructions that designate how to execute a computation. Taking a task and writing it down in a programming language that the computer can understand and execute is programming.

There were two main reasons you should learn Python.
* First it has several technical advantages compared to other programming languages.
* And second it's practical application covers several industries

It is a powerful computational tool when we have to solve complicated tasks in the field of finance, econometrics, economics, data science and machine learning.

### Features 
It is an open source, general purpose, high level programming language. 
1. Open source means it is free.Python has a large and active scientific community with access to the software source code and contributes to its continuous development and upgrading depending on users needs. This is the main reason Python is cross-platform. It is available for all major operating systems.
2. General purpose 
* suitable for analysis of financial data 
* other fields : ex used for web programming through the Django framework 
* interoperability with C, Java, R and others 
3. High level languages employ syntax a lot closer to human logic which makes the language easier to learn and implement.

Python is perfect to tackle big data as it gives us flexibility to conclude. Python's popularity lies on two main pillars.
* One is that it is an easy to learn programming language designed to be highly readable with a syntax quite clear and intuitive and 
* The second reason is its user friendliness does not take away from its strength. 

You'll need the help of a specific software or an application namely the Jupyter notebook app to program in Python. 
Jupyter is a server client application that allows you to edit your code through a web browser with programs designed to read and execute code in a specific programming language like Python

There are various ways to install Python on your computer but if you are a new Python user it is highly recommended to install anaconda. Anaconda will not only install Python but also the Jupyter notebook app as well as many packages for scientific computing and data science.

![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/python/PythonProCons.jpg)
* Extensive Libraries - Python downloads with an extensive library and it contain code for various purposes like regular expressions, documentation-generation, unit-testing, web browsers, threading, databases, CGI, email, image manipulation, and more
* Extensible - Python can be extended to other languages. You can write some of your code in languages like C++ or C.
* Embeddable - You can put your Python code in your source code of a different language, like C++. This lets us add scripting capabilities to our code in the other language.
* Improved Productivity - The language’s simplicity and extensive libraries render programmers more productive than languages like Java and C++ do. 
* IOT Opportunities - Since Python forms the basis of new platforms like Raspberry Pi, it finds the future bright for the Internet Of Things. 
* Simple and Easy - easy to learn, understand, and code.
* Readable - Because it is not such a verbose language, reading Python is much like reading English. 
* Object-Oriented - This language supports both the procedural and object-oriented programming paradigms. While functions help us with code reusability, classes and objects let us model the real world. A class allows the encapsulation of data and functions into one.
* Free and Open-Source - Like we said earlier, Python is freely available.
* Portable - Write Once Run Anywhere (WORA)
* Interpreted -Lastly, we will say that it is an interpreted language. Since statements are executed one by one, debugging is easier than in compiled languages.

Disadvantages of Python

* Speed Limitations
We have seen that Python code is executed line by line. But since Python is interpreted, it often results in slow execution. This, however, isn’t a problem unless speed is a focal point for the project. In other words, unless high speed is a requirement, the benefits offered by Python are enough to distract us from its speed limitations.
* Weak in Mobile Computing and Browsers
While it serves as an excellent server-side language, Python is much rarely seen on the client-side. Besides that, it is rarely ever used to implement smartphone-based applications.
* Design Restrictions
As you know, Python is dynamically-typed. This means that you don’t need to declare the type of variable while writing the code. It uses duck-typing. But wait, what’s that? Well, it just means that if it looks like a duck, it must be a duck. While this is easy on the programmers during coding, it can raise run-time errors.
* Underdeveloped Database Access Layers
Compared to more widely used technologies like JDBC (Java DataBase Connectivity) and ODBC (Open DataBase Connectivity), Python’s database access layers are a bit underdeveloped. Consequently, it is less often applied in huge enterprises.
 

Jupyter dashboard 
--> notes once u create and run files 
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/python/JupyterDashboard.png)
Remember you can have as many running files as you like and once loaded a file is considered a running file. Until you do not specifically shut it down.

When you create a new Python notebook file, it will be recorded in the IPython notebook format or .IPYNB for brief 

### keyboard shortcuts 
--> notes after practicing 

markdown cell - It is a cell that contains strictly documentation text not executed as a code. 

### Python 2 vs Python 3

The difference between Python 2 vs Python 3 are below 
print vs print() - Python 2 uses print command while Python 3 uses print() for the same function. print is a keyword while print() is a function.  
integer division - In Python 2 the ratio of 2 integers is always an integer ex 16/3 = 5 while in quotient is converted into a float so 16/3 = 5.333
range() vs xrange() - Python 3 range is similar to xrange in Python 2

## Variables 
- represent your data input  
Python is case sensitive so y is not same as Y
It is very important that the number of variables on that line equals the number of values. ex: x,y=(1,2) assigns 1 to x and 2 to y. However x,y=(1,2,3) will give "ValueError: too many values to unpack" error 

### Variable types 
int
float - Floating points(floats) are real numbers with a decimal point 
bool - Boolean type value is  true or false value corresponding to the machine's logic of understanding ones and zeros. Two boolean values a variable can have are True or False and they must be written with capital letters. If not written in capital letters, Python won't recognize your variable as a boolean and will display an error message

Python can automatically guess the type of data you are entering. It is within its capabilities to know for sure whether you have assigned an integer a float a boolean or a string.
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/python/Python2vsPython3.JPG)

### Arithmetic operators

1. + : Add
1. - : Subtract
1. * : Multiply
1. / : Divide 
1. % : Obtain the remainder of the division 
1. ** : calculate left operand to the power of right operand  ex : 5**3 = 125

### Other operators
1. = : assign value to the same variable  
1. "#" : Add a comment to the code. no output is generated, visible only to the programmer 
1. \ : putting backslash where you would like the end of the first line to be indicates you will continue the same command on a new line 
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/python/useBackslash1.jpg)

### Comparison operators
1. == : checks for "Equal" condition and gives boolean output 
1. != : checks for "Not equal to" condition and gives boolean output   
1. ">"
1. "<"
1. ">="
1. "<="

### Logical operators (Boolean operators) 
1. and : checks whether the two statements around it is true. 
1. or : checks whether at least one of the two statements around it is true 
1. not : leads to the opposite of the given statement. ex: not True = False 

When you combine these logical operators in a statement, **precedence is for NOT, then AND and finally OR** 
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/python/logicalOperators.png)

-- Get Notes
indexing 
indentation for structuring
 
### Identity operators 
1. is : similar to "==". ex : 5 is 6 compares 5 and 6 and returns False
1. is not : similar to "!=". ex : 5 is not 6 compares 5 and 6 and returns True

## Conditional Statements

### IF 

syntax : 

if condition : 

        condition code 
 
* we should use the double equality sign here when we are checking condition 
* colon will tell the computer what to do if the condition we just wrote has been satisfied 
* Please remember code within if block should be indented, else error will be thrown 

### IF ELSE

syntax : 

if condition : 

        condition code 
 
else : 

        else code   

### ELIF ELSE

syntax : 

if condition : 

        condition code   

elif condition : 

        condition code 
 
elif condition : 

        condition code 

---

else : 

        else code   

## Function 

Def at the beginning of the line. It is a keyword to indicate Jupyter that a function is being written. It will automatically change its font color to green.

syntax 

def function_name (parameters) : 

     function body
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/python/funcSample.png)

![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/python/funcSample1.png)

return statement says to the machine to return the value of output after the operations executed by the function. Here 12 is returned after the operation. We can return only a single result out of a function. 
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/python/funcSample2.png)

We can have a function within the function

![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/python/funcSample3.jpg)

## Built in functions in Python
 
When you install Python on your computer you are also installing some of its built in functions. This means you don't need to type their code every time you use them. These functions are already on your computer and can be applied directly.

type() function returns the data type of the parameter
int(), float() and str() functions transform their arguments in an integer, float and string data type respectively.
max() returns the highest value from a sequence of numbers.
min() returns the smallest value from a sequence of numbers.
abs() allows you to obtain the absolute value of its argument.
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/python/funcSample4.jpg)
sum() will calculate the sum of all the elements in a list designated as an argument
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/python/funcSample5.jpg)
round() returns the flow of its argument rounded to a specified number of digits after the decimal point.
pow() return the left operand to the power of right operand
len() function will tell you how many characters there are in a word. 
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/python/funcSample6.jpg)

## Sequences 


### List 

A list is a type of sequence of data points such as floats integers or strings. 
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/python/list1.jpg)
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/python/list2.jpg)

### Tuples 

Tuples are another type of data sequences but differently to lists. They are immutable i.e tuples cannot be changed or modified. So you cannot append or delete elements

Tuple is the default sequence type in Python. So if I enlist three values, the computer will perceive the new variable as a tuple 
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/python/tuples1.jpg)

--difference to b checked 
tuples are similar to lists but there are some subtle differences we should not overlook. They can be quite useful when dealing with different comma separated values. For example if we have age in years of school as variables as shown below
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/python/tuples1.jpg)
Also functions can provide tuples as return values. This is useful because a function which can only return a single value otherwise can produce a tuple holding multiple values.
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/python/tuples2.jpg)

### Dictionaries 

Dictionaries store data in a key value pair form. 
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/python/dictionary.jpg)

## Iterations 

Range object is a mere sequence of integers.
![](https://github.com/AnsuDennis/DataAnalyst/blob/master/images/python/range.png)
The stop value is a required input while the start and step values are optional. If not provided the start value will be automatically replaced with a zero and the step value would be assumed to be equal to 1.

### For loops 

syntax 

for i in list: 
  body of loop 

### While loops

every value in Python is an object. object oriented programming refers to the concept of interacting with one or more objects.Java, PHP, Python and C++ are languages supporting OOP. 


A module is a pre-written code containing definitions of variables functions and classes.
Its charm lies in the fact it can be loaded in all new programs and we need not rewrite the code manually
at the beginning of a new program 

a package is a collection or directory of related python modules.Sometimes people use the term library when referring to a package.
Python standard library is a collection of modules available as soon as you install Python.

There are four ways to import a module 
1. The syntax would allow you to omit the name of the module and the dot operator when calling this function

You see the fourth option is usually frowned upon by specialists but it can be appropriate for interactive
sessions.

Suppose you imported everything from math and then you imported a second module that contains an sqrt function. Python will choose one of the two functions but you won't be able to select the one that should be applied.
