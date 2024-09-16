![VirtualPanelBanner](https://user-images.githubusercontent.com/21175753/57934315-c0307a80-78bf-11e9-8036-76c70648bdcb.png)

**Current Release: _VirtualPanel V2.0.0 (September 2024)_** _See: [ReleaseNotes](https://github.com/JaapDanielse/VirtualPanel/wiki/ReleaseNotes)_<br>
Getting started: [Getting Started](https://github.com/JaapDanielse/VirtualPanel/wiki/Developing#getting-started)<br>

Virtual Panel is an Arduino UI toolbox for experiment control and display. It is a combination of a Windows application and two small Arduino libraries. _Writing only Arduino code_ it is easy to setup control over experiments and display results on the Panel application on your PC.

![Examples](https://user-images.githubusercontent.com/21175753/59791879-54349e00-92d3-11e9-8792-c237c23989e2.png)
<br>
_A few images of the example panels_<br>
<br>
The panel allows to select controls from an existing set of displays, LED’s, buttons, sliders and more.<br>
A button click or Scroll-bar change causes an event in the Arduino code.<br>
This way  you can set up control and output with a minimum of easily understandable extra code.<br>

### Experiment
The first intended purpose of the panel is to support experiments, making it quick to setup control and display output.
Either as text or as graph.

### Prototype
The second purpose is to support prototyping. The panel let's you figure out quickly what controls you need and how 
they should work. Making the step to a hardware implementation easier.
I find, however, that in many cases the VirtualPanel Implementation "will do" and is convenient enough to serve it's purpose.

### Features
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
The Monitor- and Info Panel have a defined appearance where the Arduino controls only the content.
The Message Log Panel simply log all messages.<br>
This setup is, of course, a choice which might not create the most elegant UI, but it is a simple and fast setup in the Arduino sketch. And it is, in many cases, a better solution than the Serial Monitor.<br>
<br>
An additional feature is file control. Allowing to create, read, update and delete files on your PC from the Arduino code.
* [File Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/File-Controls)<br>

On startup the panel automatically looks for a Virtual Panel enabled Arduino board and connects to it when found.<br>
The panel library has been tested on UNO, NANO, MEGA, MEGA2560, DUE, ESP8266, ESP32 and Micro (Leonardo).

### See also:
* [Getting Started](https://github.com/JaapDanielse/VirtualPanel/wiki/Developing#getting-started)
* [Developing](https://github.com/JaapDanielse/VirtualPanel/wiki/Developing)
* [Quick Reference Guide](https://github.com/JaapDanielse/VirtualPanel/wiki/Quick-Reference-Guide)
* [About](https://github.com/JaapDanielse/VirtualPanel/wiki/About-VirtualPanel)

