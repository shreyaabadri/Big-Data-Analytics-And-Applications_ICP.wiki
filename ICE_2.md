# BIG DATA ANALYTICS AND APPLICATIONS 

## IN-CLASS EXERCISE #2

## Team Members

**Name & Class ID :** 
Shreyaa Sridhar - 21  &  Khushbu Shashikant Kolhe - 9 

**Lab ID :** 5-1

## Objective

Write a spark program to group the words in a given text file based on their starting letters.


## Features

## Steps (for each step, explain about input/output/code snippet including screenshots)

1. The libraries are imported and then we initialize spark.
    Data from text file is read and stored into a variable.
    The following transformations are performed on the data: a. FlatMap - to flatten and reshape the input b. Split(by space) and Distinct - self explainatory c. Map - to create value pair (key - first char of the word , value - word). d. GroupBy - group the key which is first letter and all the words for the letter e. mapValues(.map(._2).mkString(",")) - to remove Compact Buffer from output.
    Then the transformed data is stored in folder ICE2Output in the format - letter, ()

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_2/Documentation/code.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_2/Documentation/code%202.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_2/Documentation/output%201.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_2/Documentation/output%202.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_2/Documentation/output%203.png">



## References

https://spark.apache.org/examples.html

https://www.tutorialkart.com/apache-spark/scala-spark-shell-example/
