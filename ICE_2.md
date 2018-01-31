# BIG DATA ANALYTICS AND APPLICATIONS 

## IN-CLASS EXERCISE #2

## Team Members

**Name & Class ID :** 
Shreyaa Sridhar - 21  &  Khushbu Shashikant Kolhe - 9 

**Lab ID :** 5-1

## Objective

Write a spark program to group the words in a given text file based on their starting letters.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_2/Documentation/example-in-out.JPG">

## Features

* parallelize() - Parallelized collections are created by calling SparkContext’s parallelize method on an existing collection in your driver program. The elements of the collection are copied to form a distributed dataset that can be operated on in parallel.  

* groupBy() - GroupBy method takes a predicate function as its parameter and uses it to group elements by key and values into a Map collection.

## Steps involved

1. The spark libraries are imported and then we initialize spark.

2. Input is taken in the form of parallelized collection using parallelize() function. 

3. To group based on the first letter, we have used groupBy() function.

4. Then the data is stored in folder Output.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_2/Documentation/code.png">

5. Code ran successfully. 

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_2/Documentation/code%202.png">

6. Outputs were generated successfully.

Output is obtained by grouping the input values based on their first letter and save in the output file.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_2/Documentation/output%201.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_2/Documentation/output%202.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_2/Documentation/output%203.png">

## Map Reduce Concept Used

The following Map Reduce concept is used on the input to achieve the output.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_2/Documentation/mapreduce-concept.png">

## Source Code 

https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/tree/master/ICE_2/Source%20code

## Configuration 

* Intellij IDE 

* Apache Spark( we have used the spark 2.2.1 version )

## Contribution

We contributed equally for this assignment.

Shreyaa Sridhar(21) - 50%

Khushbu Shashikant Kolhe(9) - 50%

## References

https://spark.apache.org/examples.html

https://spark.apache.org/docs/2.2.0/rdd-programming-guide.html

https://www.tutorialkart.com/apache-spark/scala-spark-shell-example/
