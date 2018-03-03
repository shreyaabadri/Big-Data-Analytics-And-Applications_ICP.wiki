# BIG DATA ANALYTICS AND APPLICATIONS 

## IN-CLASS EXERCISE #7

## Team Members

**Name & Class ID :** 

Shreyaa Sridhar - 21  

Khushbu Shashikant Kolhe - 9 


**Lab ID :** 5-1

## Objective

To write a Tensor Flow program for the following Task.Implement Linear Regression for the given data

**trX=np.linespace(0,10,100)**

**trY=4*trX+6**

and report its 

1. Training cost

2. Testing cost 

3. Absolute Mean Square Loss Difference.

Also, add noise to the training data(trX,trY).

## Features

### Tensorflow

TensorFlow™ is an open source software library for numerical computation using data flow graphs. Nodes in the graph represent mathematical operations, while the graph edges represent the multidimensional data arrays (tensors) communicated between them. The flexible architecture allows you to deploy computation to one or more CPUs or GPUs in a desktop, server, or mobile device with a single API. TensorFlow was originally developed by researchers and engineers working on the Google Brain Team within Google's Machine Intelligence research organization for the purposes of conducting machine learning and deep neural networks research, but the system is general enough to be applicable in a wide variety of other domains as well.

### numpy.random.randn

Return a sample (or samples) from the “standard normal” distribution.

If positive, int_like or int-convertible arguments are provided, randn generates an array of shape (d0, d1, ..., dn), filled with random floats sampled from a univariate “normal” (Gaussian) distribution of mean 0 and variance 1 (if any of the d_i are floats, they are first converted to integers by truncation). A single float randomly sampled from the distribution is returned if no argument is provided.

**Examples** 

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_7/Documentation/example1.JPG">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_7/Documentation/example2.JPG">



## Steps Involved

**Source Code for the Linear Regression Python Code** 

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_7/Documentation/code1.JPG">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_7/Documentation/code2.JPG">

Output was generated successfully.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_7/Documentation/output1.png">

So we have added noise for the training data and output was generated successfully. 

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_7/Documentation/output2.png">

## Source Code 

https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/tree/master/ICE_7/Source%20Code

## Configuration 

* PyCharm  

* Tensorflow using Anaconda 3

* Python 3.5 


## Contribution

We contributed equally for this assignment.

Shreyaa Sridhar(21) - 50%

Khushbu Shashikant Kolhe(9) - 50%

## References

https://docs.scipy.org/doc/numpy/reference/generated/numpy.random.randn.html

http://www.machinelearninguru.com/deep_learning/tensorflow/machine_learning_basics/linear_regresstion/linear_regression.html

