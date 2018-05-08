Trello link: https://trello.com/c/McHxLivF/67-object-recognition

# Module
##Description
This module detects and recognizes objects in a 2D image using a sample image. A sample image of the object we wish to detect is taken and cropped accordingly. It is then used as input for the object recognition software, which attempts to detect features in said image. The software will then try to match these features with a live video feed, allowing us to detect whether or not that object is contained within the video feed, as well as the orientation the object might have, in respect to the orientation given in the sample image.



## Functionalities
The modules is able to detect a given object inside an image.
It will return the position of said object, as well as its orientation whenever possible.

## Required Hardware
NVidia Jetson TX2

# Development Log

# Research Summary
### Method
The object recognition could be done with 2 different methods. 
First is the algorithmic method. For this we recommend the SURF algorithm, as it can accurately recognize an object while still being high speed. The other option is to use machine learning. This method could deliver even more accuracy, but that depends entirely on trained model. A model can be trained with images that have already been classified, either by a human or by another model.
When a model is trained enough it could detect objects under most lightning conditions with high speed, but when a model is insufficiently trained, it won't find it at all.

### Hardware
For maximum speed while still maintaining a certain level of accuracy, a device with a dedicated GPU is highly advised. For example, a Raspberry Pi 3B is able to fulfill this requirement, as it contains both a CPU and GPU. If the budget is sufficient, an Nvidia Tegra platform is also very useful, given that is has support for CUDA.