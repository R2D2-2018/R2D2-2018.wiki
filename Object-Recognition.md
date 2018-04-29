Trello link: https://trello.com/c/McHxLivF/67-object-recognition

# Module
## Description
This module detects and recognizes objects in a 2D image using an 'object description'. An object description is basically a description on how certain objects can be recognized. The object descriptions have to be created by user of the module. How can this module find your object. It will then determine the size, color, type and location of the object(s) in the image.

## Functionalities
The modules is able to detect an object inside an image.
It will return a list with object conforming to the specifications given by a descriptor.
This list will contain at least size and location.

## Required Hardware

# Development Log

# Research Summary
### Method
The object recognition could be done with 2 different methods. 
First is the algorithmic method. For this we recommend the SURF algorithm, as it can accurately recognize an object while still being high speed. The other option is to use machine learning. This method could deliver even more accuracy, but that depends entirely on trained model. A model can be trained with images that have already been classified, either by a human or by another model.
When a model is trained enough it could detect objects under most lightning conditions with high speed, but when a model is insufficiantly trained, it won't find it at all.

### Hardware
For maximum speed while still maintaining a certain level of accuracy, a device with a deticated GPU is highly advised. For example, a Raspberry Pi 3B is able to fulfill this requirement, as it contains both a CPU and GPU. If the budget is sufficiant, an Nvidia Tegra platform is also very usefull, given that is has support for CUDA.