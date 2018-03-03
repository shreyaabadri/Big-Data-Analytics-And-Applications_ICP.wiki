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

**Tensorflow**

**numpy.random.randn**

Return a sample (or samples) from the “standard normal” distribution.

If positive, int_like or int-convertible arguments are provided, randn generates an array of shape (d0, d1, ..., dn), filled with random floats sampled from a univariate “normal” (Gaussian) distribution of mean 0 and variance 1 (if any of the d_i are floats, they are first converted to integers by truncation). A single float randomly sampled from the distribution is returned if no argument is provided.

`Example` 

`>>> np.random.randn()`

`2.1923875335537315 #random`

`>>> 2.5 * np.random.randn(2, 4) + 3`

`array([[-4.49401501,  4.00950034, -1.81814867,  7.29718677],  #random`

       `[ 0.39924804,  4.68456316,  4.99394529,  4.84057254]]) #random`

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

