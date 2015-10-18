If your algorithm needs to handle Mouse and Keyboard events you need to

1. Create a class that inherits from the **ProccessFrame** class
2. Implement the actions in the mouse and keyboard event methods
3. Tell the **Processor** class to listen to mouse events with _.listenToMouseEvents()_ method
4. Tell the **Processor** class to listen to keyboard events with _.listenToKeyboardEvents()_ method
5. Implement the ```C++ void operator()(size_t frameN, Mat &input , Mat &output) ``` with your implementation

The following example displays a class that implement the _leftButtonDown_ and _keyboardInput_ events:

```C++
#include "viva.h"

using namespace viva;

class EdgeClass : public ProcessFrame
{
public:
    void operator()(size_t frameN, Mat &input, Mat &output)
    {
        GaussianBlur(input, output, Size(7,7), 1.5, 1.5);
        Canny(output, output, 0, 30, 3);
    }
    void leftButtonDown(int x, int y, int flags)
    {
        cout << "left click at: "<< x << ", " << y << endl;
    };
    void keyboardInput(int key)
    {
        cout << "key " << key << " pressed" << endl;
    };
    
};

int main(int argc, const char * argv[])
{

    Ptr<ProcessFrame> edge = new EdgeClass();
    Processor processor;
    processor.setProcess(edge);
    processor.listenToMouseEvents();
    processor.listenToKeyboardEvents();
    processor.run();
    
    return 0;
}
```

For a complete list of available events check the [MouseListener and KeyboardListener classes](https://github.com/asolis/vivaVideo/wiki/The-MouseListener-and-KeyboardListener-Classes). 