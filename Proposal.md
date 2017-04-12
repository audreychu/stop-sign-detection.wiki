# Welcome to the Stop Sign Detection wiki!

## Table of Contents
1. Goals
2. Questions of Interest
3. Statistical Methods
4. Data
5. Milestones
6. Outcomes and Pitfalls
7. Appendix

## Goals
Detection of stop signs
Identify distance and speed from stop sign

Summary
We plan to develop an algorithm and program to distinguish the presence of a stop sign in a photograph.  We will use neural networks and image/object recognition.  As stated in class, tackling the case of machine learning or facial recognition in autonomous cars in ten weeks will be unfeasible, we opted for a related but more simple goal.  Specifically, we hope to use images from current datasets and combine our own pictures scraped from Google images as training data.  This will ideally utilize our web scraping skills.  For Goal 2, we will use the Youtube API as well as video data set (Laboratory for Intelligent and Safe Automobiles video dataset) to determine the distance from and time from stop sign.

Why are we doing this?
Object recognition and machine/computer vision have many applications.  For example, it can be used to substitute labor and more efficiently complete a job.  In our case, stop sign recognition is a very introductory foundation for autonomous cars. If we are able to implement a system that takes in a live video feed, we could create a light weight early detection system capable of alerting potentially distracted drivers of approaching stop signs.  Stakeholders include a variety of people including those who work in the industry as well as drivers looking for a early warning system for safety. 

## Questions of Interest
Is there a stop sign in view?
If so, how far is the sign?  
How fast is the camera moving relative to the position of the stop sign


Alternative Questions of Interest
Can the same method for stop sign detections be applied to classify other traffic signs?
Identify speed limit signs and the speed displayed on them

## Statistical Methods
What we already know:
- Python, we’ll collaborate on Github as suggested
- Traditional classification methods
    - logistic regression
    - weighted K nearest neighbor, etc.
What we need to learn:
- Convolutional Neural networks
- Tensorflow
- Tflearn or Tensorlayer or Keras
- Image feature extraction

## Data
- Laboratory for Intelligent and Safe Automobiles Traffic Dataset (http://cvrr.ucsd.edu/LISA/lisa-traffic-sign-dataset.html).  Includes 47 US sign types, 7855 annotations (type, position,  occluded (yes/no), roadside (yes/no)) on 6610 frames.  The videos have also been split up into tracks and all annotations are saved in plain text .csv-files (~7.7 GB).

- https://github.com/mbasilyan/Stop-Sign-Detection/tree/master/Stop%20Sign%20Dataset Contains 200 images of which 100 contain stop signs and 100 do not contain stop signs.

- Google images

- Youtube API for dashboard videos

## Milestones
- Learning how neural networks work
- Learning Tensorflow, Tensorlayer or TFlearn or Keras
- Creating and training a Convolutional Neural Network 
- Making the model scaleable, implementing a version capable of accepting live video feed

## Outcomes and Pitfalls 

Successful Outcomes
Ideally, we will be able to correctly identify stop signs in a photograph and determine the time and distance from the sign.  In the case that our timeline overestimates work required, we would also like to classify different types of traffic signs (yield, lights, speed limit).

Potential Pitfalls
In the case that our neural network method is not a good stop sign classifier, we will need to explore other methods such as decision trees and template matching, which will include learning more about recurrent neural networks and dense convolutional networks.

## Appendix

Appendix

Additional and Referenced Resources:
- https://medium.com/@ageitgey/machine-learning-is-fun-part-3-deep-learning-and-convolutional-neural-networks-f40359318721
- https://www.quora.com/What-is-max-pooling-in-convolutional-neural-networks
- https://ujjwalkarn.me/2016/08/11/intuitive-explanation-convnets/
- https://cloud.google.com/blog/big-data/2017/01/learn-tensorflow-and-deep-learning-without-a-phd
- http://www.welchlabs.com/blog/?offset=1420203660000
- https://arxiv.org/abs/1608.06993

Optimistic Questions of Interest:
- Should the car begin to break? Given current speed and distance?

