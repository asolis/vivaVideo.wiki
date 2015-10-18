## Save Your Output to a Video File
You can specify a filename to save your algorithms results in a video file. 

```C++
int main(int argc, const char * argv[])
{
    
    auto processFrame = [](size_t frameN, Mat &input, Mat &output){
        GaussianBlur(input, output, Size(7,7), 1.5, 1.5);
        Canny(output, output, 0, 30, 3);
    };
    
    Ptr<Input> input = new CameraInput(0);
    Ptr<Output> output = new VideoOutput("video.avi");

    Processor processor;
    processor.setInput(input);
    processor.setOutput(output);
    processor.setProcess(processFrame);
    processor.run();
    
    return 0;
}
```

The VideoOutput class takes a string as its first argument, the filename – the filename of the video to create (e.g. "video.avi"). By default the VideoOutput class tries to generate a video using the MPEG-4 codec. 

The **setOutput** method sets the **Processor** class to use the output instance (i.e. VideoOutput). 
```C++
processor.setOutput(output);
```
The **Processor** class will create a new thread to process the writing process to disk using the specified Output instance (i.e. VideoOutput). Each **output** image created by the lambda function will be directed to the VideoOutput instance and written to disk. 

You can force the image size of your output by passing a second argument specifying the desired resolution. If you would like to use the original resolution a value of Size(-1,-1) should be passed (i.e. default value Size(-1,-1)). VideoOutput will use the dimension of the first processed image for the video. 

```C++
Ptr<Output> output = new VideoOutput("video.avi", Size(640,480));
```

A third argument specifies the frames per second (fps) of your video (e.g. default value 30). 

```C++
Ptr<Output> output = new VideoOutput("video.avi", Size(640,480), 30);
```

A fourth argument specifies the video codec to use for your output (Note: OpenCV access the video codec in your  system to generate the video file). If the video codec selected is not present in your system, no video file will be created. Default value is CODEC::MPEG4. 

```C++
Ptr<Output> output = new VideoOutput("video.avi", Size(640,480), 30, CODEC::MPEG4);
```

**WINDOWS USER** _you can specify the  fourth argument with the value CODEC::LIST. OpenCV will show a popup windows with the available codecs in your system and allow you to select one from the list._ 


A fifth argument specifies the OpenCV color space conversion code to apply to the **output** images generated in the lambda function. By default no code conversion is applied to the images (i.e. default value - 1). 

```C++
Ptr<Output> output = new VideoOutput("video.avi", Size(640,480), 30, CODEC::MPEG4, CV_RGB2GRAY);
```
This is useful in the case you want to generate in a different color spectrum from the one you outputted in your lambda function. (e.g. CV_GRAY2RGB, CV_RGB2HLS, ... etc)
