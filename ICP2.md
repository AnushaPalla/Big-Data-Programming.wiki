## Name: Anusha Palla
## Class ID: 22

### Question 1

Counting the frequency of words in the given input with MapReduce algorithm

Install Intellij Idea on cloudera

Steps:
1)  Create a java class Import all the required packages.

2) Define two classes for WordCount program one is mapper class and other is reducer class 

3) Mapper class reads each line at a time and splits the lines into tokens and outputs key value pairs for each word in the input file. This key value pair emitted by Mapper class is taken as input by reducer class

4) Reducer class takes input from mapper class and adds the count of each word and outputs in key value pairs

5) Save and create a input file with list of words and then run the wordcount program. This gives the output in output directory in key value pairs 

![](https://github.com/AnushaPalla/Big-Data-Programming/blob/master/ICP2/Documentation/wordcount.JPG)

![](https://github.com/AnushaPalla/Big-Data-Programming/blob/master/ICP2/Documentation/input1.JPG)

![](https://github.com/AnushaPalla/Big-Data-Programming/blob/master/ICP2/Documentation/output1%20new.JPG)


### Question 2:

Counting the frequency of odd number and even numbers in the given input with MapReduce algorithm

Steps:

1)Create a java class Import all the required packages.

2) Define two classes for EvenOdd program one is mapper class and other is reducer class 

3) Mapper class reads each line at a time and splits the lines into tokens and outputs key value pairs for each word in the input file. Here an if condition is written to check whether the given number is even or odd. This key value pair emitted by Mapper class is taken as input by reducer class

4) Reducer class takes input from mapper class and adds the count of each word and outputs in key value pairs

5) Save and create a input file with list of numbers and then run the EvenOddprogram. This gives the output in output directory in key value pairs.

![](https://github.com/AnushaPalla/Big-Data-Programming/blob/master/ICP2/Documentation/evenodd.JPG)

![](https://github.com/AnushaPalla/Big-Data-Programming/blob/master/ICP2/Documentation/input2.JPG)

![](https://github.com/AnushaPalla/Big-Data-Programming/blob/master/ICP2/Documentation/output2.JPG)


### Question 3:

![](https://github.com/AnushaPalla/Big-Data-Programming/blob/master/ICP2/Documentation/ques3.JPG)

![](https://github.com/AnushaPalla/Big-Data-Programming/blob/master/ICP2/Documentation/ques3%20input.JPG)

![](https://github.com/AnushaPalla/Big-Data-Programming/blob/master/ICP2/Documentation/ques3%20output.JPG)
