# BIG DATA ANALYTICS AND APPLICATIONS 

## IN-CLASS EXERCISE #4

## Team Members

**Name & Class ID :** 

 Khushbu Shashikant Kolhe - 9 & 
Shreyaa Sridhar - 21  

**Lab ID :** 5-1

## Objective
To calculate the Confusion Matrix for the below data and also compute Accuracy, Misclassification Rate, True Positive Rate, False Positive Rate, Specificity, Precision and Prevalence. 

![image](https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_4/Documentation/dataset.JPG)

<img width="25%" height="45%" src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_4/Documentation/dataset.JPG">

## Features

Confusion Matrix: 
        A confusion matrix is a table that is often used to describe the performance of a classification model (or "classifier") on a set of test data for which the true values are known. The confusion matrix itself is relatively simple to understand, but the related terminology can be confusing.

![image](https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_4/Documentation/Diagram.png )




True Positive (TP) - Action is positive and prediction is also positive
True Negative (TN) - Action is negative and prediction is also negative
False Positive (FP) - Action is negative but prediction is positive
False Negative (FN) - Action is positive but prediction is negative



## Steps involved

Input is the comma separated text file sample.txt as shown below
<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_4/Documentation/Input.png>

Loading the data from sample.txt and parse it. Assign the decimal values to man and woman such as man = 0.0 and woman = 1.0

![image](https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_4/Documentation/Part1Code.png )

Forming the confusion matrix using the MulticlassMetrics().

![image](https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_4/Documentation/FormingConfusionMatrix.png )


Calculating accuracy, Misclassification Rate, True Positive Rate, False Positive Rate, Specificity,Precision,Prevalence.

![image](https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_4/Documentation/ParametersOutput.png )


Output

![image](https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_4/Documentation/Output.png> )

## Source Code 

https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/tree/master/ICE_4/Source/ConfusionMatrixFinal

## Configuration 

* Intellij IDE 

* Apache Spark( we have used the spark 2.2.1 version )

## Contribution

We contributed equally for this assignment.

Khushbu Shashikant Kolhe(9) - 50%

Shreyaa Sridhar(21) - 50%

## References

https://spark.apache.org/docs/1.6.1/mllib-evaluation-metrics.html

http://www.ritchieng.com/machine-learning-evaluate-classification-model/

https://machinelearningmastery.com/confusion-matrix-machine-learning/