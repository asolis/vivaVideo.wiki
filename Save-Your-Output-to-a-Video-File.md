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