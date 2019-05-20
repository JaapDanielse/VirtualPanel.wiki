![VirtualPanelBanner](https://user-images.githubusercontent.com/21175753/57934315-c0307a80-78bf-11e9-8036-76c70648bdcb.png)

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
The VirtualPanel application features 5 panels with different functions: 

* [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)<br>Basic set of Buttons, Displays, Led's and 
  Sliders.<br>This panel is always visible.
* [Monitor Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Monitor-Panel)<br>
  Additional display space (for instance for debugging)<br> and a scroll box for logging.
* [Graph Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel)<br>
  Graph and draw functionality.
* [Info-Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Info-Panel)<br>
  Informational text on your experiment.
* [Message Log Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Message-Panel)<br>
  Messages log of communication between Arduino and VirtualPanel.

The Main Panel and Graph Panel feature a predefined set of controls that can be selected from the Arduino.
The Monitor- and Info Panel have a defined appearance where the the Arduino controls only the content.
The Message Log Panel simply log all messages.<br>

This setup is, of course, a choice which might not create the most elegant UI, but it is simple and fast setup in the Arduin sketch. And it is, in many cases, a better solution than the Serial Monitor.<br>
<br>
On start the panel automatically looks for a Virtual Panel enabled Arduino board and connects to it when found.<br>
The panel library has been tested on UNO, NANO, MEGA, MEGA2560, DUE, ESP8266 and ESP32.

### See also:

* [Developing](https://github.com/JaapDanielse/VirtualPanel/wiki/Developing)
* [Application Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Application-Controls)
* [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)
* [Graph Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel)
* [Monitor Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Monitor-Panel)
* [Message Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Message-Panel)
* [Info-Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Info-Panel)
