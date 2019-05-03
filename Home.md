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
<br>
Next to the main panel there are some auxiliary panels:
* A Monitor panel for additional display space (for instance for debugging)<br> and a scroll box for logging.
* A Graph panel supporting graph and draw functionality.
* A Info panel to add information text on your experiment.
* And the message log panel where all messages between Arduino and Panel listed.

The panel automatically looks for a Virtual Panel enabled Arduino board and connects to it when found.<br>

## Programming

The main idea of VirtualPanel is to keep things as simple as possible but at the same time create many possibilities.<br>
As an illustration the code needed to set a basic program using 





### See also:

* [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)
* [Graph Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel)
* [Monitor Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Monitor-Panel)
* [Message Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Message-Panel)
* [Info-Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Info-Panel)
