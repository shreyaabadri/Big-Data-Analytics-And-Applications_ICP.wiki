# BIG DATA ANALYTICS AND APPLICATIONS 

## IN-CLASS EXERCISE #9

## Team Members

**Name & Class ID :** 

Shreyaa Sridhar - 21  

Khushbu Shashikant Kolhe - 9 


**Lab ID :** 5-1

## Objective

To implement CNN model for the given MNIST data.

1. Train CNN model using different optimizers and compare their results.

2. Change the configuration of the CNN model. Use filter size 16, 36 and 128 . Report the results.

3. Show the tensor board of the tasks

## Features

### Tensorflow

TensorFlow is an open source software library for numerical computation using data flow graphs. Nodes in the graph represent mathematical operations, while the graph edges represent the multidimensional data arrays (tensors) communicated between them. The flexible architecture allows you to deploy computation to one or more CPUs or GPUs in a desktop, server, or mobile device with a single API. TensorFlow was originally developed by researchers and engineers working on the Google Brain Team within Google's Machine Intelligence research organization for the purposes of conducting machine learning and deep neural networks research, but the system is general enough to be applicable in a wide variety of other domains as well.

### MNIST Classification

MNIST is a simple computer vision dataset. It consists of images of handwritten digits like these:

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_9/Documentation/5041.JPG">

It also includes labels for each image, telling us which digit it is. For example, the labels for the above images are 5, 0, 4, and 1.

The MNIST data is hosted on Yann LeCun's website. If you are copying and pasting in the code from this tutorial, start here with these two lines of code which will download and read in the data automatically:

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_9/Documentation/code.JPG">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_9/Documentation/image.JPG">

Each image in MNIST has a corresponding label, a number between 0 and 9 representing the digit drawn in the image.

### Convolutional Neural Network 

In machine learning, a convolutional neural network (CNN, or ConvNet) is a type of feed-forward artificial neural network in which the connectivity pattern between its neurons is inspired by the organization of the animal visual cortex. Individual cortical neurons respond to stimuli in a restricted region of space known as the receptive field. The receptive fields of different neurons partially overlap such that they tile the visual field. The response of an individual neuron to stimuli within its receptive field can be approximated mathematically by a convolution operation.Convolutional networks were inspired by biological processes and are variations of multilayer perceptrons designed to use minimal amounts of preprocessing.They have wide applications in image and video recognition, recommender systems and natural language processing.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_9/Documentation/cnn.JPG">

### AdamOptimizer

The Adam optimization algorithm is an extension to stochastic gradient descent that has recently seen broader adoption for deep learning applications in computer vision and natural language processing.A learning rate is maintained for each network weight (parameter) and separately adapted as learning unfolds.

### AdagradOptimizer

Adaptive Gradient Algorithm (AdaGrad) that maintains a per-parameter learning rate that improves performance on problems with sparse gradients (e.g. natural language and computer vision problems).

## Steps Involved

### AdamOptimizer (filter size of 32 and 64)

This is the code given for tutorial. Here AdamOptimizer is used with filter size of 32 and 64.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_9/Documentation/original.JPG">

Log file was generated successfully.

**Accuracy is 94.66%**

Now to view the tensorboard for our CNN model, we have used the command 

**tensorboard --logdir=logs**

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_9/Documentation/originalwithtensorboard.JPG">

Now opening the link generated to view the tensorboard.

**Cross-Entropy**

The cross entropy has decreased very slowly from approx. 5.00 in first epoch to approx. 0.30 in the 500th epoch.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_9/Documentation/originalcrossentropy.png">

**Distribution**

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_9/Documentation/originaldist.png">

**Graph**

The graph visualization helps to understand the complicated tensorflow computation. 

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_9/Documentation/originalgraph.png">

**Histogram**

The histogram shows how the distribution of tensors like weight, bias, cross_entropy has changed over time. 

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_9/Documentation/originalhist.png">


### AdamOptimizer (filter size of 16, 36 and 128)

Here AdamOptimizer is used with filter size of 16, 36 and 128.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_9/Documentation/adamwithfilter.JPG">

Log file was generated successfully.

**Accuracy is 89.89%**

Now to view the tensorboard for our CNN model, we have used the command 

**tensorboard --logdir=logs**

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_9/Documentation/adamwithfiltertensorboard.JPG">

Now opening the link generated to view the tensorboard.

**Cross-Entropy**

The cross entropy has decreased very slowly from approx. 2.70 in first epoch to approx. 0.50 in the 500th epoch.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_9/Documentation/adamwithfiltercrossentropy.png">

**Distribution**

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_9/Documentation/adamwithfilterdist.png">

**Graph**

The graph visualization helps to understand the complicated tensorflow computation

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_9/Documentation/adamwithfiltergraph.png">

**Histogram**

The histogram shows how the distribution of tensors like weight, bias, cross_entropy has changed over time. 

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_9/Documentation/adamwithfilterhist.png">

### AdagradOptimizer (filter size of 32 and 64)

This is the code given for tutorial. Here AdagradOptimizer is used with filter size of 32 and 64.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_9/Documentation/adagrad.JPG">

Log file was generated successfully.

**Accuracy is 53.96%**

Now to view the tensorboard for our CNN model, we have used the command 

**tensorboard --logdir=logs**

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_9/Documentation/adagradtensorboard.JPG">

Now opening the link generated to view the tensorboard.

**Cross-Entropy**

The cross entropy has decreased very slowly from approx. 12.00 in first epoch to approx. 4.00 in the 500th epoch.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_9/Documentation/adagradcrossentropy.png">

**Distribution**

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_9/Documentation/adagraddist.png">

**Graph**

The graph visualization helps to understand the complicated tensorflow computation

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_9/Documentation/adagradgraph.png">

**Histogram**

The histogram shows how the distribution of tensors like weight, bias, cross_entropy has changed over time.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_9/Documentation/adagradhist.png">

### AdagradOptimizer (filter size of 16, 36 and 128)

This is the code given for tutorial. Here AdagradOptimizer is used with filter size of 16, 36 and 128.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_9/Documentation/adagradwithfilter.JPG">

Log file was generated successfully.

**Accuracy is 17.17%**

Now to view the tensorboard for our CNN model, we have used the command 

**tensorboard --logdir=logs**

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_9/Documentation/adagradwithfiltertensorboard.JPG">

Now opening the link generated to view the tensorboard.

**Cross-Entropy**


The cross entropy has decreased very slowly from approx. 3.20 in first epoch to approx. 2.40 in the 500th epoch.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_9/Documentation/adagradwithfiltercrossentropy.png">

**Distribution**

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_9/Documentation/adagradwithfilterdist.png">

**Graph**

The graph visualization helps to understand the complicated tensorflow computation.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_9/Documentation/adagradwithfiltergraph.png">

**Histogram**

The histogram shows how the distribution of tensors like weight, bias, cross_entropy has changed over time.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_9/Documentation/adagradwithfilterhist.png">

## Comparing accuracy of AdamOptimizer and AdagradOptimizer

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_9/Documentation/accuracy.JPG">

Based on the MNIST data considered, the AdamOptimizer with using filter size of 32 and 64 has a higher accuracy of 94.66%.

On comparing the accuracies of AdamOptimizer and AdagradOptimizer, we can see that AdamOptimizer has better accuracy in general.
 
## Source Code 

### AdamOptimizer with original filter size 32 and 64

https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/tree/master/ICE_9/Source%20Code/original

### AdagradOptimizer with original filter size 32 and 64

https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/tree/master/ICE_9/Source%20Code/adagradoptimizer

### AdamOptimizer with filter size 16, 36 and 128

https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/tree/master/ICE_9/Source%20Code/filter

### AdagradOptimizer with filter size 16, 36 and 128

https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/tree/master/ICE_9/Source%20Code/optimizerfilter

## Configuration 

* PyCharm  

* Tensorflow using Anaconda 3

* Python 3.6 


## Contribution

We contributed equally for this assignment.

Shreyaa Sridhar(21) - 50%

Khushbu Shashikant Kolhe(9) - 50%

## References

https://www.tensorflow.org/api_guides/python/train

http://cv-tricks.com/tensorflow-tutorial/training-convolutional-neural-network-for-image-classification/

https://www.tensorflow.org/api_docs/python/tf/train/AdamOptimizer

https://www.tensorflow.org/api_docs/python/tf/train/AdagradOptimizer