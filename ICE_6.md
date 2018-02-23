# BIG DATA ANALYTICS AND APPLICATIONS 

## IN-CLASS EXERCISE #6

## Team Members

**Name & Class ID :** 

Shreyaa Sridhar - 21  

Khushbu Shashikant Kolhe - 9 


**Lab ID :** 5-1

## Objective

To use the video key frames from previous assignment for Image Classification/Object Detection Problem. Handle fuzzy classification/object detection task using at least two classification algorithms (e.g., Decision Tree, Random Forest, Naïve Bayes). Report the accuracy and confusion matrix obtained.In the Wiki Page, include a brief description of your dataset and your approach and results for image classification.

## Features

### Random Forest Model

Random forests or random decision forests are an ensemble learning method for classification, regression and other tasks, that operate by constructing a multitude of decision trees at training time and outputting the class that is the mode of the classes (classification) or mean prediction (regression) of the individual trees.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/rf1.JPG">


### Decision Tree Model

Decision tree learning uses a decision tree (as a predictive model) to go from observations about an item (represented in the branches) to conclusions about the item's target value (represented in the leaves). It is one of the predictive modelling approaches used in statistics, data mining and machine learning. Tree models where the target variable can take a discrete set of values are called classification trees; in these tree structures, leaves represent class labels and branches represent conjunctions of features that lead to those class labels. Decision trees where the target variable can take continuous values (typically real numbers) are called regression trees.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/decisiontree1.JPG">

Information Gain from a decision tree is calculated by 
 
<img src="https://github.com/shreyaabadri/Big-Data-Analytics-and-Applications-Lab-Assignments/blob/master/LAB2/Documentation/decisiontree2.JPG">

### Confusion Matrix

A confusion matrix is a table that is often used to describe the performance of a classification model (or "classifier") on a set of test data for which the true values are known. The confusion matrix itself is relatively simple to understand, but the related terminology can be confusing.

![image](https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_4/Documentation/Diagram.png )

True Positive (TP) - Action is positive and prediction is also positive

True Negative (TN) - Action is negative and prediction is also negative

False Positive (FP) - Action is negative but prediction is positive

False Negative (FN) - Action is positive but prediction is negative
 

### Accuracy 

Accuracy of a model is given by how often is the classifier correct. Formula Used to calculate the accuracy of a model is 

**Accuracy = (TP+TN)/total**

### OpenIMAJ

OpenIMAJ is a set of libraries and tools for multimedia content analysis and content generation. OpenIMAJ is very broad and contains everything from state-of-the-art computer vision and advanced data clustering, through to software that performs analysis on the content, layout and structure of webpages.

## Steps involved

In this assignment, we have considered three class - **"Tacos, Chalopas, Waffle"** , related to our project ( which is about Food recognition ). 

First we ran the ObjectDetection.java code to detect the objects from the video and extract the features. 

Code ran successfully and output Features.txt was generated.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_6/Documentation/ObjectDetection.java.png">

**Features.txt** 

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_6/Documentation/featuresGenerated.png">

Then, to extract features we are using the keyframes generated from previous assignment. 

Code ran successfully and features for each type of food was generated ( Tacos.txt, Chalopas.txt, Waffle.txt )

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_6/Documentation/ObjectFeatureExtraction.png">

Now for Image Classification, we have used the features.txt , tacos.txt, chalopas.txt and waffle.txt to classify image.

For testFeatures.txt , we have combined the values generated in Tacos.txt, Chalopas.txt and Waffle.txt.

**TestFeatures.txt**

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_6/Documentation/TextFeaturesGenerated.png">

Train data is considered as Features.txt and test data as testFeatures.txt.

Now the decision tree model is run and confusion matrix and accuracy was generated based on our model.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_6/Documentation/DesicionTreeConfusionMatrix.png">

Then the Random Forest Model is run and confusion matrix and accuracy was generated based on our model.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_6/Documentation/RandomForestConfusionMatrix.png">

### Summary

Based on our video , the accuracy of the model is 33% which same in both decision tree and random forest calculation.

## Source Code 

### Feature Extraction

https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/tree/master/ICE_6/Source/FeatureExtraction

### Image Classification

https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/tree/master/ICE_6/Source/ImageClassification



## Configuration 

* Intellij IDE 

* Apache Spark( we have used the spark 2.2.1 version )

* NodeJS 


## Contribution

We contributed equally for this assignment.

Shreyaa Sridhar(21) - 50%

Khushbu Shashikant Kolhe(9) - 50%





