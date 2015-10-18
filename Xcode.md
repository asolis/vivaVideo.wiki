##The vivaVideo framework in Xcode. 

### Requirements 
* Opencv > 2.4.x
* CMake > 3.2.x
* Xcode > 7.x.x

### CMake
Open CMake and point your source folder to your working copy repository (e.g. /Users/andres/vivaVideo)
and set your build folder inside your working copy (i.e. /Users/andres/vivaVideo/build).  Click the **Configure** button. CMake will ask to create the folder for you if it does not exist. Click Yes.

[[https://raw.githubusercontent.com/wiki/asolis/vivaVideo/images/xcode/cmake1.png]]

Specify Xcode as the generator

[[https://raw.githubusercontent.com/wiki/asolis/vivaVideo/images/xcode/cmake2.png]]


Set the **OpenCV_DIR** variable to point to your OpenCV installation folder containing the OpenCV's **"\*.cmake"** files, by default /usr/local/share/OpenCV/. Click **Configure** again.
 
[[https://raw.githubusercontent.com/wiki/asolis/vivaVideo/images/xcode/cmake3.png]]

Click the **Generate** button

[[https://raw.githubusercontent.com/wiki/asolis/vivaVideo/images/xcode/cmake4.png]]

I everything is OK you will find your **vivaVideo.xcodeproj** inside your **build** folder.

[[https://raw.githubusercontent.com/wiki/asolis/vivaVideo/images/xcode/proj.png]]

Open the project and select **vivaVideo** as your target

[[https://raw.githubusercontent.com/wiki/asolis/vivaVideo/images/xcode/proj1.png]]

Your project is already in place and configured to use the **vivalib** framework and OpenCV libraries. 


[[https://raw.githubusercontent.com/wiki/asolis/vivaVideo/images/xcode/proj2.png]]