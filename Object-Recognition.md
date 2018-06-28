See the modules [Trello card](https://trello.com/c/McHxLivF/67-object-recognition) and [Trello board](https://trello.com/b/wFDaN4Xj/object-recognition).
## Description
This module detects and recognizes objects in a 2D image using a sample image. A sample image of the object we wish to detect is taken and cropped accordingly. It is then used as input for the object recognition software, which attempts to detect features in said image. The software will then try to match these features with a live video feed, allowing us to detect whether or not that object is contained within the video feed, as well as the orientation and position the object might have, in respect to the orientation found in the sample image.

Objects will be matched according to a ranking algorithm named [FLANN](https://www.cs.ubc.ca/research/flann/). With this algorithm and a simple formula a percentage will be calculated of how closely the sample input matches the root input.

## Functionalities
### Target Functionalities
#### Sample images
You can make SampleImage objects which hold an openCV cv::Mat image, source path to the image, and an isValid Boolean to keep track whether a path is valid or not.
* **Including:**
  * `#include sample_image.hpp`
* **Instantiating:**
  * `SampleImage sampleImage0;` : initialize without image path.
  * `SampleImage sampleImage1(path);` : initialize with path to an image or camera address (0 to 9).
* **Setters**
  * `sampleImage1.setPath(path);` : set path to an image or camera address (0 to 9).
  * `sampleImage1.setPath(sampleImage0);` : set the image path with the image path of an other SampleImage.
* **Getters**
  * `sampleImage1.getPath();` : Get the path from the SampleImage.
  * `sampleImage1.getImage();` : Get the cv::Mat image from the SampleImage. In case a camera is used as source, this function will also update the image with the current image from the camera. This way, the function can be used in a loop to get a live feed.
  * `sampleImage1.getIsValid();` : Get the current status of the path; valid or invalid.

#### Image Object
The current state of ImageObject is mostly dummy implemented methods, they do nothing in their current state.
* **Adding samples to container:**
  * `addSample(sampleImage)` : Add a SampleImage object to the SampleImages container sampleImages.
  * `addSamples(sampleImage[0..*])` : Add one or more SampleImage object to the SampleImages container sampleImages.
* **Removing samples from container:**
  * `deleteSample(image)` : Delete SampleImage
  * `deleteSamples(images[0..*])` : Delete SampleImages

* **Set the ImageObject image:**
  * `setImage(image)` : Sets the ImageObject SampleImage image.

* **Compare ImageObject with samples:**
  * `compare()` : Compares the ImageObject image with the SampleImages in sampleImages to see whether the objects in sampleImages can be detected in image.


* **Load image**
  * `loadImage(image)` : Loads in an image or image feed path.

* **Get resulting image:**
  * `getResults()` : return the object recognized image.

* **Feature extraction:**
  * `extractFeatures(image: SampleImage)` : Extracts the features of the sample image and creates a feature list.

* **Feature detection:**
  * `detectFeatures(features: FeatureList)`: Detects given features of the loaded image or image feed path.

* **Get MetaData results:**
  * `getResultsMetaData()` : Returns the metadata such as position, orientation etc. of the recognized result image.

### Current Functionalities
#### Sample images
You can make SampleImage objects which hold an openCV cv::Mat image, source path to the image, and an isValid Boolean to keep track whether a path is valid or not.
* **Including:**
  * `#include sample_image.hpp`
* **Instantiating:**
  * `SampleImage sampleImage0;` : initialize without image path.
  * `SampleImage sampleImage1(path);` : initialize with path to an image or camera address (0 to 9).
* **Setters**
  * `sampleImage1.setPath(path);` : set path to an image or camera address (0 to 9).
  * `sampleImage1.setPath(sampleImage0);` : set the image path with the image path of an other SampleImage.
* **Getters**
  * `sampleImage1.getPath();` : Get the path from the SampleImage.
  * `sampleImage1.getImage();` : Get the cv::Mat image from the SampleImage. In case a camera is used as source, this function will also update the image with the current image from the camera. This way, the function can be used in a loop to get a live feed.
  * `sampleImage1.getIsValid();` : Get the current status of the path; valid or invalid.

#### Image Object
The current state of ImageObject is mostly dummy implemented methods, they do nothing in their current state.
* **Adding samples to container:**
  * `addSample(SampleImage sampleImage)` : dummy
  * `addSample(SampleImage sampleImage)` : dummy
* **Removing samples from container:**
  * `deleteSample()` : dummy
  * `deleteSamples()` : dummy

* **Set the ImageObject image:**
  * `setImage(image)` : dummy

* **Compare ImageObject with samples:**
  * `compare()` : dummy

## Required Hardware
- PC with minimum requirements OpenCV (see [required hardware for OpenCV](http://opencv-users.1802565.n2.nabble.com/Minimum-Hardware-For-OpenCV-td5434841.html))
- Camera (simple USB webcam)

### Pin Layout Diagram



## Software dependencies
The required Build Environment version to use this module is PC. OpenCV will have to be included to use this module.

### Install and user Guide
This module requires OpenCV to be installed in the build environment. We wrote a shell script for Linux users (on Debian or Ubuntu based distributions) which can be found in the root folder of the module.
By including `open_cv.hpp` it's possible to use the openCV library.
Use`sh opencv_install.sh` to install OpenCV in the build environment (Debian based Linux only).


## Class Diagram
![](https://i.imgur.com/j5QXiUS.png)

## Tests

## Development Log

## Sprint 6, team 2 (18-06-18 till 25-06-18)
The board announced that his sprint will be the last one where we can work on new features.
We wrote a shell script which allows Linux users to install opencv and there is a header file called `open_cv.hpp` which can be used to include openCV. Demo code was written in `/src/main.cpp` which allows you to load in an image and the program will display that image in a window using openCV. Vertical slice 7 was completed.
We started on VS8. A SampleImage class has been made which encapsulates an openCV image. It contains the image, it's path and a variable determining whether that path is valid or not.

An attempt to install openCV on the Jetson TX2 was made, however, the currently available Jetson is bricked. The decision has been made to make this module work on a linux environment instead. For the next sprint the things that are left to do is to (re-)implement the code to extract the features from a SampleImage and a SourceImage. And the code to compare these two images. Both these things are basic functions that are available in openCV.

VS8 was completed: the SampleImage dummy class was already completed. A second class called ImageObject was created; a simple dummy class with dummy functions. ImageObject holds SampleImages and an image (also a SampleImage object for simplicity). In the future the image will be compared with the sample images and see if the object(s) in the sample images can be detected in the image. Image can be a single image, or an image feed.

VS9 was completed: the SampleImage could already hold an image, but now it can include a default image from the module directory. SampleImage is extended to enable live video feed compatibility. When the program starts, the user is prompted for an image. First, the user can choose between a default image or a custom file or feed. When the custom option is chosen, the user can either enter the full path to the image on the user's filesystem, or the address of a connected camera (by default '0', when more cameras are connected or the USB settings have changed this can be a value between '1' and '9'). The image is updated from the camera when getImage() is called (which returns the cv::Mat image).


## Sprint 5, team 2 (04-06-18 till 17-06-18)
In this sprint the module was transferred from team 6 to team 2. Initially we had to review the code. Because of the scale of this module, the code review took up a relative large amount of time. We came to the conclusion that we'd need to "repair" the code, meaning that we have to review every file and rewrite parts where necessary. Because the module's git repository and trello board are much behind and no vertical slice (product) has ever been delivered properly, we suggested starting over in a clean branch while using the old code (found in the most recent feature branch) as reference. We put this in a request ([document](https://docs.google.com/document/d/1QkB4mX2FE5P9gjh-uYmvHx_dWXWaRObBgKOV6nj4sEI/edit?usp=sharing)) which has been submitted to and later approved by the board. The reparation process has been split up in vertical slices (see [module board](https://trello.com/b/wFDaN4Xj/object-recognition)) which will be worked on in the coming sprints.

## Sprint 4, team 6 (28-05-18 till 03-06-18)

During the fourth sprint we were finally able to fully integrate OpenCV into the build environment. This meant that all scripts now function properly, all includes are correct and Travis correctly downloads, installs and builds OpenCV before building our project. To accomplish this, I (Dylan) have edited the following files:
* CMakeLists.txt
* Sources.cmake
* TestModule.cmake
* BuildModule.cmake
* Travis.yml
In order to make this work. Copying these files will allow anyone to use OpenCV, assuming it's already installed and linked to in the $PATH-variables. All these files could in theory work with other modules, because no single path has been hardcoded. As such, other developers may utilise any or all of the aforementioned files in their project(s).

We further managed to calculate the [homograph](https://en.wikipedia.org/wiki/Homography_(computer_vision)) matrix of an object by first detecting it and then applying a algorithm to find [this](https://docs.opencv.org/3.4.1/d9/dab/tutorial_homography.html). There were many complications and errors which occurred. If you get an error like "floating-point-exception-core-dump",
this is because of the frame memory of opencv when using a webcam. just unplug the device and re run the code a couple of times.

## Sprint 3, team 6 (21-05-18 to 27-05-18)
When writing the code for the OpenCv HighGui abstraction module, we came across a pitfall. In order to use this HighGui module correctly it is required to take all the resources of the main thread. This is not uncommon for GUI libraries to do, because it is easier to implement. This does how every not neglect the fact that running any code in the library alongside the window, is not possible. OpenCv clearly mentions and recommends to **NOT** run the GUI inside another thread besides the main thread. There also many articles online like [this one](http://answers.opencv.org/question/88461/stdthread-imshow-no-windows-created/) which claim the same. 

This recommendation mainly is given due to the fact that many people use basic multi-threading libraries like `<p.thread>` and expect for the code to "work it self out". This very dangerous and can have bad results to the stability of the code. To address this problem two solutions have been found.

### Proper solution:
When doing some research, a good Queue based multi-threading library that integrates (and has been tested) named [TBB](https://www.theimpossiblecode.com/blog/faster-opencv-smiles-tbb/) has been found. This library is quite bare bones and difficult to use which caused me to put this option on hold for the next sprints. 

### Temporary solution:
It is also possible to just let these concurrent tasks to execute "serially" with the GUI. To achieve this i used the C++ library `<functional>` to create function container that can be filled with a function pointer or lambda. 

With this temporary solution i managed to extend the capabilities of the library and allow a live video feed to be inserted and compared real-time _(within the time it takes to load the next frame)_ with a sample image.

Furthermore, when trying to properly build the project with CMake, we came across a platitude of difficulties pertaining to the inclusion of OpenCV. I (Dylan) spent the majority of the previous week implementing OpenCV-inclusion properly in CMakeLists.txt, Sources.cmake, BuildModule.cmake and TestModule.cmake. This meant properly including OpenCV as fetched from the $PATH variable and making it compatible with every build environment path theoretically possible. This also meant calling the function target_link_libraries after the creation of both the build executable and the unit test main. As such, the build environment now works properly (save for Travis CLI) using the Cmake files I uploaded to the git, assuming the paths of all inclusions are the same. As for Travis CLI, the entire script requires us to first install the 10+ GB of OpenCV files properly before including them, so in order for me to get this to work properly I will discuss this issue with my team's lead, in hopes of having a properly working travis.yml-file in the repository as soon as possible.


## Sprint 2, team 6 (14-5-18 to 20-5-18)
We found a problem with implementing OpenCv4Tegra with our current code layout. The nonfree module of normal OpenCV, which contains the SURF and SIFT algorithm, is patented and for this reason these algorithms are not available in OpenCV4Tegra. We did not some research and came across this [webpage](https://elinux.org/Jetson/Installing_OpenCV) which goes in-depth to find a solution to this problem.
Furthermore, [this](https://www.jetsonhacks.com/2015/06/14/ros-opencv-and-opencv4tegra-on-the-nvidia-jetson-tk1/) is also a good source for information.

This fix ensured that we did not have to adjust our code layout to be to run OpenCv4Tegra with our existing code. We added a new [feature](https://github.com/R2D2-2018/OBJECT_RECOGNITION/commit/5a8424d688faf5541ffcad4a058fb164c62c0d70) which enables the user to load in an image from a file path and give this input from command prompt, either through executive parameters or inserting the path in command prompt via std::cin/std::cout. 

We also ensured that the next team could easily get the module up and running when setting up OpenCV on their computer by providing an install guide which can be found in the folder:
"external/libraries/open_cv_install_guide.txt".

The extended and reformatted class diagrams can be found [here](https://drive.google.com/open?id=1Sl2uBOBCg9x7C39v-X1ua7eZBLY0dZxr) 

### Sneak peak:
The current commit in the feature branch contains the basic code which enables the user to detect and compute descriptors and match them into a list. This match list however cannot be visualized (yet).    



## Sprint 1, team 6 (7-5-18 to 13-5-18)
First of all, in order for the module to better fit in line with current vision techniques as described in the object recognition research paper, we decided to rewrite the module description. The reasoning for which can be found in the [comment section below](https://trello.com/c/McHxLivF/67-object-recognition#comment-5af1a8ed69fe586901ecc989).

After rewriting the module description, we started working on our backlog Trello board, providing each vertical slice with a proper description, a definition of done & ready and a priority flag. After this was finished, we created an (initial) class diagram and a zero version of the codebase. The class diagram was made using Visual Paradigm (.vpp) and can be downloaded from [here](https://drive.google.com/open?id=1yJngVtzF0uaTVNfDy2VsREUgz8Avzzh7).

Based off of this class diagram, we have made a zero version of the codebase in the development branch of the OBJECT_RECOGNITION git repository. This version contains a brief description in doxygen for each .hpp file.



Class diagram:
![](https://i.imgur.com/j5QXiUS.png)

# Research Summary
### Method
The object recognition could be done with 2 different methods. 
First is the algorithmic method. For this we recommend the SURF algorithm, as it can accurately recognize an object while still being high speed. The other option is to use machine learning. This method could deliver even more accuracy, but that depends entirely on trained model. A model can be trained with images that have already been classified, either by a human or by another model.
When a model is trained enough it could detect objects under most lightning conditions with high speed, but when a model is insufficiently trained, it won't find it at all.

Full research: [link](https://drive.google.com/open?id=12p6QPxUbTrzQYzzVN6vqTBdBXSvQSkHi)

### Hardware
For best compatibility using a x86 or x64 PC with Linux or Window is recommended.

For maximum speed while still maintaining a certain level of accuracy and low power usage, a device with a dedicated GPU is highly advised. For example, a Raspberry Pi 3B is able to fulfill this requirement, as it contains both a CPU and GPU. If the budget is sufficient, an Nvidia Jetson platform is also very useful, given that is has support for CUDA.

### Software 
We require that you to install OpenCV 3.4.1 and any version of OpenCV4Tegra.