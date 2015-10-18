The **vivalib** framework provides a couple of useful classes to select different output devices such as:
* video file
* saving images to a folder

You could also extend the framework by [Creating an Output Class]()

The **vivalib** framework provides a couple of useful classes for different output devices such as:
* video file -  **VideoOutput**
* saving images to a folder - **ImageOutput**

The **vivalib** framework uses and extends the functionalities of OpenCV's VideoWriter API by implementing a set
of classes that follow the **Output** class interface of our framework. It creates a separated thread that writes images generated from your framework and save them to disk.

By default, if no output is specified the **Processor** will not save the algorithm output and no thread will be created for this task. 


You could also extend the framework by [Creating your own Output Class]()