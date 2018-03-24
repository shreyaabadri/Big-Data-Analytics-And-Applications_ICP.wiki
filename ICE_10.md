# BIG DATA ANALYTICS AND APPLICATIONS 

## IN-CLASS EXERCISE #10

## Team Members

**Name & Class ID :** 

Shreyaa Sridhar - 21  

Khushbu Shashikant Kolhe - 9 


**Lab ID :** 5-1

## Objective

To train the given dataset for 100 iterations using the inception model and report accuracy. Also provide TensorBoard
visualizations for Training, weights, loss etc. and validation.

## Features

### Tensorflow

TensorFlow is an open source software library for numerical computation using data flow graphs. Nodes in the graph represent mathematical operations, while the graph edges represent the multidimensional data arrays (tensors) communicated between them. The flexible architecture allows you to deploy computation to one or more CPUs or GPUs in a desktop, server, or mobile device with a single API. TensorFlow was originally developed by researchers and engineers working on the Google Brain Team within Google's Machine Intelligence research organization for the purposes of conducting machine learning and deep neural networks research, but the system is general enough to be applicable in a wide variety of other domains as well.

### Inception-V3

Inception-v3 is trained for the ImageNet Large Visual Recognition Challenge using the data from 2012. This is a standard task in computer vision, where models try to classify entire images into 1000 classes.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/inceptionV3.png">


### GoogleNet Inception

Inception layers are repeated many times, leading to a 22-layer deep model in the case of the GoogLeNet model.
GoogLeNet architecture with nine inception modules is

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/googleNet.png">


## Steps Involved

### For 100 iterations

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/test%20image.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/retrain.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/label_image.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/output_labels.png">

**Tensorboard for retrain_logs**

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/tensorboard.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/legend.JPG">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/accuracy.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/cross-entropy.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/final_training.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/final_training%202.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/graph100.JPG">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/dist_activations.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/dist_finaltraining1.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/dist_ft2.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/hist_activations.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/hist_ft1.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/hist_ft2.png">


### For 200 iterations

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/200_iterations/retrain.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/200_iterations/label_image.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/output_labels.png">

**Tensorboard for retrain_logs**

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/200_iterations/tensroboard.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/200_iterations/accuracy.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/200_iterations/cross-entropy.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/200_iterations/final_training1.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/200_iterations/ft2.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/200_iterations/graph.JPG">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/200_iterations/dist_activations.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/200_iterations/dist_ft1.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/200_iterations/dist_ft2.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/200_iterations/hist_activations.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/200_iterations/hist_ft1.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/200_iterations/hist_ft2.png">



## Source Code 

### For 100 iterations

https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/tree/master/ICE_10/Source%20Code/RetrainInceptionFinalLayer_100iterations

### For 200 iterations

https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/tree/master/ICE_10/Source%20Code/RetrainInceptionFinalLayer_200iterations


## Configuration 

* PyCharm  

* Tensorflow using Anaconda 3

* Python 3.6 


## Contribution

We contributed equally for this assignment.

Shreyaa Sridhar(21) - 50%

Khushbu Shashikant Kolhe(9) - 50%

## References