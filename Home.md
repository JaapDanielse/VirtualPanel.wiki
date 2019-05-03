## VirtualPanel
Virtual Panel is a combination of a small windows application  and a Arduino library.<br>
This combination makes it easy to setup control over experiments and display results on the Panel by only writing Arduino code.<br>
<br>
![](https://user-images.githubusercontent.com/21175753/57141786-568e7780-6dbb-11e9-8c4b-bcc3f1a9e9ab.png)<br>
_Example panel_<br>
<br>
The panel allows to select controls from an existing set of displays, LED’s, buttons, sliders and more.<br>
A button click or Scroll-bar change causes an event in the Arduino code.<br>
This way  you can set up control and output with a minimum of easy understandable extra code.<br>
<br>
The main Panel features 4 displays,  13 led’s, 17 buttons and 5 sliders. However, you need to trade in 3 buttons for each slider.<br>
This is, of course, a choice which might not create the most elegant UI, but it is simple and fast to implement. 
And it is, in many cases, a better sulution than the monitor panel.<br>
<br>
Next to the main panel there are some auxiliary panels:
* A Monitor panel for additional display space (for instance for debugging)<br> and a scroll box for logging.
* A Graph panel supporting graph and draw functionality.
* A Info panel to add information text on your experiment.
* And the message log panel where all messages between Arduino and Panel listed.

The panel automatically looks for a Virtual Panel enabled Arduino board and connects to it when found.<br>

### Programming

The main idea of VirtualPanel is to keep things as simple as possible but at the same time create many possibilities. 
As an illustration the code needed to set a basic program using the panel as controler.<br>

```C
#include "VirtualPanel.h" // Includes VirtualPanel Lib

bool    Power = false;
int16_t Value = 0;

void setup() {
  Panel.Init(); // Initialize the panel communifcations
}

void loop() {
  Panel.Receive(); // Handle incoming panel data (must be in the loop)

  if (Power) Value = random(1,100); else Value = 0; // My (dummy) proces
  Panel.Send(Display_1,Value); // Send to the panel
  delay(250);
}

void PanelCallback(int event, int type) { // Panel callback routine
  switch (event) {
    case PanelConnected: // Event received when connected to the panel
      Panel.Send(ApplicationName,"Minimal"); // Set the application name
      Panel.Send(Led_1,"$OFF"); // Led 1 off
      Panel.Send(Button_3,"on/off"); // Button 3 visible, text "on\noff"
      break;
    case Button_3: // Event received when button 3 is clicked
      Power = !Power; // Toggle power status
      if (Power)
        Panel.Send(Led_1,"$RED"); // Set led 1 to "Red" when Power
      else
        Panel.Send(Led_1,"$OFF"); // Set led 1 to "Off" (Black) when not Power
      break;
  }
}
```

Ok, it is no more than a button controlling a led and a display-line. 
It is also real small in terms of code lines (40).
You can find this program in the Examples directory of the Arduino VirtualPanel Library together 
with a whole list of other examples and showcases.<br>
The last includes a set functional instruments such as a Frequency counter, an Oscilloscope and a Logic Analyzer.
The panel library has been tested on UNO, NANO, MEGA, MEGA2560, DUE, ESP8266 and ESP32.

### Considerations
There are many pro's and con's regarding the way I set up VirtualPanel. I have had many discussions on this topic.
I can understand different viewpoints and I took these to heart as much as posible. In some cases however choices needed to be made. I created a page to explain the why of those choices:<br> 
[Considerations](https://github.com/JaapDanielse/VirtualPanel/wiki/Considerations)<br>

### See also:

* [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)
* [Graph Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel)
* [Monitor Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Monitor-Panel)
* [Message Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Message-Panel)
* [Info-Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Info-Panel)
