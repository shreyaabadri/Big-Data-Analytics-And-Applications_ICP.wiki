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


In this exercise, we are using flower images of roses, tulips and sunflower as input. First, we care retraining the final layer of our model and obtaining the accuracy.

Then we use a test image to evaluate, which contains different objects and check the prediction of what it predicts more.

### For 100 iterations

We are first retaining with 100 iterations.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/retrain.png">

Retrain logs are obtained.In the logs there are separate folders for train and validation.

**Accuracy of our model is 88.6%**

We are using the following test image to predict the object.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/test%20image.png">

Then we run the **label_image.py** to check what it predicts more.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/label_image.png">

Here it shows roses with an accuracy of **65.8%** , sunflower is **21%** and tulips **13.1%**

Output_labels.txt was generated on running the code.
 
<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/output_labels.png">

**Tensorboard for retrain_logs**

Here we have run the retrain_logs to view the tensorboard of train and validation logs.

First, we ran the command to visualize the tensorboard

**tensorboard --logdir=retrain_logs**

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/tensorboard.png">

The following is the legend for our visualizations, where train is in orange and validation is in blue.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/legend.JPG">

**Accuracy**

We can see how the accuracy increases for 100 iterations for train and validation.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/accuracy.png">

**Cross-entropy**

Here we can see how the cross-entropy decreases for 100 iterations for train and validation.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/cross-entropy.png">

This shows the summaries of Biases for min, max, standard deviation and mean.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/final_training.png">

This shows the summaries of Weights for min, max, standard deviation and mean.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/final_training%202.png">

**Graph** 

The graph visualization helps to understand the complicated tensorflow computation. 

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/graph100.JPG">

**Distributions**

The following shows the activations, pre-activations, biases histogram and weights histogram for the distributions changed over time.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/dist_activations.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/dist_finaltraining1.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/dist_ft2.png">

**Histograms**

The following shows the activations, pre-activations, biases histogram and weights histogram for the histograms changed over time.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/hist_activations.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/hist_ft1.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/hist_ft2.png">


### For 200 iterations

We are first retaining with 200 iterations.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/200_iterations/retrain200.png">

Retrain logs are obtained.In the logs there are separate folders for train and validation.

**Accuracy of our model is 91.1%**

We are using the same test image to predict the object.

Then we run the **label_image.py** to check what it predicts more.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/200_iterations/label_image.png">

Here it shows roses with an accuracy of **76.3%** , tulips is **12.2%** and sunflower is **11.4%**

Output_labels.txt was generated on running the code.
 

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/output_labels.png">

**Tensorboard for retrain_logs**

Here we have run the retrain_logs to view the tensorboard of train and validation logs.

First, we ran the command to visualize the tensorboard

**tensorboard --logdir=retrain_logs**

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/200_iterations/tensroboard.png">

The following is the legend for our visualizations, where train is in orange and validation is in blue.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/100_iterations/legend.JPG">

**Accuracy**

We can see how the accuracy increases for 200 iterations for train and validation.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/200_iterations/accuracy.png">

**Cross-entropy**

Here we can see how the cross-entropy decreases for 200 iterations for train and validation.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/200_iterations/cross-entropy.png">

This shows the summaries of Biases for min, max, standard deviation and mean.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/200_iterations/final_training1.png">

This shows the summaries of Weights for min, max, standard deviation and mean.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/200_iterations/ft2.png">

**Graph**

The graph visualization helps to understand the complicated tensorflow computation. 

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/200_iterations/graph.JPG">

**Distributions**

The following shows the activations, pre-activations, biases histogram and weights histogram for the distributions changed over time.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/200_iterations/dist_activations.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/200_iterations/dist_ft1.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/200_iterations/dist_ft2.png">

**Histograms**

The following shows the activations, pre-activations, biases histogram and weights histogram for the histograms changed over time.

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/200_iterations/hist_activations.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/200_iterations/hist_ft1.png">

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/200_iterations/hist_ft2.png">

## Discussions on Accuracy

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/accuracy1.JPG">

On comparing the accuracy of our model for 100 and 200 iterations, we can see that the accuracy is 91.4% which is more when we use 200 iterations. So our model works better when we use 200 iterations.

Now when testing the accuracy of the objects in the test image, 

<img src="https://github.com/shreyaabadri/Big-Data-Analytics-And-Applications_ICP/blob/master/ICE_10/Documentation/accuracy2.JPG"> 

Here we can see in both 100 and 200 iterations the accuracy is more for roses. But when we use 200 iterations, the next best image predicted is tulips which is not even in the test image. In that case, 100 iterations model works better. It predicts the second best as Sunflower which is present in the image.

 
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

https://www.tensorflow.org/tutorials/image_recognition

https://www.tensorflow.org/tutorials/image_retraining

https://becominghuman.ai/transfer-learning-retraining-inception-v3-for-custom-image-classification-2820f653c557