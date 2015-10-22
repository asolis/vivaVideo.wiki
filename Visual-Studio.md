##The vivaVideo framework in Visual Studio 2013. 

### Requirements 
* [OpenCV](http://opencv.org) > 2.4.x
* [CMake](https://cmake.org) > 3.2.x
* [Xcode](https://developer.apple.com/xcode/download/) > 7.x.x

### Clone git repository

Clone **vivaVideo** repository to the folder when you wish to create your working copy, e.g., C:/Users/andres/Documents/Visual Studio 2013/Projects/.

[[https://raw.githubusercontent.com/wiki/asolis/vivaVideo/images/vs/Capture10.PNG]]

[[https://raw.githubusercontent.com/wiki/asolis/vivaVideo/images/vs/Capture11.PNG]]


### CMake
Open CMake and point your source folder to your working copy repository (e.g. C:/Users/andres/Documents/Visual Studio 2013/Projects/vivaVideo )
and set your build folder inside your working copy (i.e. C:/Users/andres/Documents/Visual Studio 2013/Projects/vivaVideo/build).  Click the **Configure** button. CMake will ask to create the folder for you if it does not exist. Click Yes.

[[https://raw.githubusercontent.com/wiki/asolis/vivaVideo/images/vs/Capture2.PNG]]

Specify Visual Studio 12 2013 Win64 as the generator

[[https://raw.githubusercontent.com/wiki/asolis/vivaVideo/images/vs/Capture3.PNG]]


Set the **OpenCV_DIR** variable to point to your OpenCV installation folder containing the OpenCV's **"\*.cmake"** files, e.g., C:\OpenCV241\opencv\buid. Click **Configure** again.

[[https://raw.githubusercontent.com/wiki/asolis/vivaVideo/images/vs/Capture4.PNG]]

Click the **Generate** button

[[https://raw.githubusercontent.com/wiki/asolis/vivaVideo/images/vs/Capture6.PNG]]

I everything is OK you will find your **vivaVideo.xcodeproj** inside your **build** folder.


[[https://raw.githubusercontent.com/wiki/asolis/vivaVideo/images/vs/Capture7.PNG]]

Open the project and select **vivaVideo** as your "StartUp project" 

[[https://raw.githubusercontent.com/wiki/asolis/vivaVideo/images/vs/Capture8.PNG]]

Your project is already in place and configured to use the **vivalib** framework and OpenCV libraries. 


[[https://raw.githubusercontent.com/wiki/asolis/vivaVideo/images/vs/Capture9.PNG]]