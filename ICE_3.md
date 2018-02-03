# BIG DATA ANALYTICS AND APPLICATIONS 

## IN-CLASS EXERCISE #3

## Team Members

**Name & Class ID :** 

Shreyaa Sridhar - 21  &  Khushbu Shashikant Kolhe - 9 

**Lab ID :** 5-1

## Objective

* To implement Linear Regression Model on provided 3D Road Network (North Jutland, Denmark) Data Set.

1. Build the model using 50 iterations

2. Split data into 70% training and 30% testing

3. Report Training Mean Square Error

4. Report Test Mean Square Error

* To implement K-Mean Clustering on provided 3D Road Network (North Jutland, Denmark) Data Set.

1. Cluster the data into 3 and 4 classes

2. Evaluate clustering by computing Within Set Sum of Squared Errors

3. Compare their results

## Features

**K-means -** K-means is one of the most commonly used clustering algorithms that clusters the data points into a predefined number of clusters. k is the number of desired clusters. 

**Linear Regression -** Linear regression is a popular method to predict a categorical response. It is a special case of Generalized Linear models that predicts the probability of the outcomes. In spark.ml linear regression can be used to predict a binary outcome by using binomial Linear regression, or it can be used to predict a multiclass outcome by using multinomial linear regression. 


## Steps involved

### Linear Regression

1. The spark libraries are imported and then we initialize spark.

2. Loading the data from 3D_spatial_network.txt and parse it. 

3. Split data into training (70%) and test (30%).

4. Building the model number of iterations=50 and stepsize= 0.00000001

5. Evaluated the model on test and compute the training error

6. Saved the class in the output file

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_3/Documentation/linear_code1.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_3/Documentation/linear_code2.png">

7. Code ran successfully and the outputs were generated.The models built were saved as folders.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_3/Documentation/linear_regression.png">

**Output Values :**

Training Mean Squared Error = 1.9917554352564056E16

Test Mean Squared Error = 1.9011546678205304E16

### KMeansClustering

1. The spark libraries are imported and then we initialize spark.

2. Loading the data from 3D_spatial_network.txt and parse it. 

3. Cluster the data into three classes using KMeans for 50 and 20 iterations.

4. Evaluate clustering by computing Within Set Sum of Squared Errors.

5. Predict and analyse clusters are in training data 

6. Saved the class in the output file

7. Repeat the same for four classes of cluster for 50 and 20 iterations.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_3/Documentation/kmeans_code1.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_3/Documentation/kmeans_code2.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_3/Documentation/kmeans_code3.png">

8. Code ran successfully and outputs were generated successfully.The models built were saved as folders.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_3/Documentation/kmeans.png">

**Output for KMeans for 3 classes and 50 iterations :**

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_3/Documentation/output_kmeans_3_50.png">

**Output for KMeans for 4 classes and 50 iterations :** 

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_3/Documentation/output_kmeans_4_50.png">

**Output for KMeans for 3 classes and 20 iterations :** 

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_3/Documentation/output_kmeans_3_20.png">

**Output for KMeans for 4 classes and 50 iterations :** 

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_3/Documentation/output_kmeans_4_20.png">

## Comparing the KMeans result

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_3/Documentation/result.png">

The table shows that the error is more when there is three classes of clusters irrespective of any number of iterations. When there is four classes of clusters it shows a huge difference in the WSSS Error considering 50 and 20 iterations. The Kmeans model shows since the error is less when 4 classes and 50 iterations are used , it a better model. 

## Source Code 

### Linear Regression 

https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/tree/master/ICE_3/Source%20Code/Linear

### KMeans Clustering

https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/tree/master/ICE_3/Source%20Code/kMeans


## Configuration 

* Intellij IDE 

* Apache Spark( we have used the spark 2.2.1 version )

## Contribution

We contributed equally for this assignment.

Shreyaa Sridhar(21) - 50%

Khushbu Shashikant Kolhe(9) - 50%

## References

https://spark.apache.org/examples.html

https://spark.apache.org/docs/1.5.2/mllib-linear-methods.html

https://spark.apache.org/docs/2.2.0/ml-clustering.html

https://spark.apache.org/docs/2.2.0/mllib-clustering.html

https://spark.apache.org/docs/1.2.2/mllib-clustering.html
