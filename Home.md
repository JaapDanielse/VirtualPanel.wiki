# VirtualPanel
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
This is, of course, a choice which might not create the most elegant UI, but it is simple and fast to implement.<br>
And it is, in many cases, a better sulution than the monitor panel.<br>
<br>
Next to the main panel there are some auxiliary panels:
* A Monitor panel for additional display space (for instance for debugging)<br> and a scroll box for logging.
* A Graph panel supporting graph and draw functionality.
* A Info panel to add information text on your experiment.
* And the message log panel where all messages between Arduino and Panel listed.

The panel automatically looks for a Virtual Panel enabled Arduino board and connects to it when found.<br>

## Programming

The main idea of VirtualPanel is to keep things as simple as possible but at the same time create many possibilities.<br>
As an illustration the code needed to set a basic program using the panel as controler.<br>

```C
#include "VirtualPanel.h" // Includes VirtualPanel Lib

bool    Power = false;
int16_t Value = 0;

void setup() {
  Panel.Init(); // 
}

void loop() {
  Panel.Receive(); // handle panel events form the panel (must be in the loop)
  if (Power) Value = random(1,100); else Value = 0; // my own proces
  Panel.Send(Display_1,Value); 
  delay(250);
}

void PanelCallback(int event, int type) 
{ 
  switch (event) {
    case PanelConnected:
      Panel.Send(ApplicationName,"Minimal");
      Panel.Send(Led_1,"$OFF");
      Panel.Send(Button_3,"on/off");
    break;

    case Button_3:
      Power = !Power;
      if (Power)
        Panel.Send(Led_1,"$RED");
      else
        Panel.Send(Led_1,"$OFF");
    break;
  }
}
```

### See also:

* [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)
* [Graph Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel)
* [Monitor Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Monitor-Panel)
* [Message Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Message-Panel)
* [Info-Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Info-Panel)
