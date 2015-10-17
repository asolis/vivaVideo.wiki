### Requirements
Before starting to use the **vivaVideo** project,  you need to install the OpenCV library and the CMake cross-platform build system for your platform: 
* [OpenCV](http://opencv.org/quickstart.html) (recommended version 2.4.xx)
* [CMake](https://cmake.org) (recommended version > 3.2.x)

After installing OpenCV and CMake in your system,  clone the **vivaVideo** repository 

https://github.com/asolis/vivaVideo.git 

Assuming you cloned the git repository in a **vivaVideo** folder inside your home folder: 
* Mac: /Users/**username**/vivaVideo 
* Linux: /home/**username**/vivaVideo
* Windows: C:\\Users\\**username**\\vivaVideo

(**username** is your system username)


###CMake

Open the CMake GUI and point the source code to your working copy path:

e.g. /Users/**username**/vivaVideo

Point CMake's build folder (i.e. "Where to build the binaries") to your build folder path:

e.g. /Users/**username**/vivaVideo/build/

If the folder doesn't exist CMake will ask for permission to create the specified folder for you. 

### Add OpenCV to your **videoVideo** project

Inside CMake click the **Configure** button and specify the generator for this project

Set the OpenCV_DIR to your installed OpenCV folder containing these files:
* OpenCVConfig-version.cmake
* OpenCVConfig.cmake


Click the **Configure** button again and make sure CMake finds your OpenCV installation.

Click the **Generate** button. 

if everything went OK you will the following messages inn the CMake window 
>>Project name: videoVideo

>>Configuring done

>>Generating done

Your built project is now  inside the **build** folder. 

### Development Environments
* [Setting up vivaVideo in XCode](https://github.com/asolis/vivaVideo/wiki/Setting-up-vivaVideo-in-XCode)
* [Setting up vivaVideo in Visual Studio 2013]()






