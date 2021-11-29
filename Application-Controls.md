### PanelConnected
When the panel connects to an Arduino (using the VirtualPanel Lib) a void event is generated on the PannelConnected channel allowing the Arduino to initialize (configure) the panel as required.<br>
Reserved Channel: [PanelConnected](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelConnected-Channel)
<br>

### Reset
To reset the panel for re-initializing (for instance for using multiple layouts in one application) a reset 
event can be created over the reset channel. This will again result in a void PannelConnected event.<br>
Reserved Channel: [Reset](https://github.com/JaapDanielse/VirtualPanel/wiki/Reset-Channel)
<br>

### DynamicDisplay
To avoid the need to time the output of frequently changing data to the displays on the Arduino avoiding congestion of the serial data. A panel timed void event over the DynamicDisplay channel can be set up to request display updates.
The interval can be set.<br>
Reserved Channel: [DynamicDisplay](https://github.com/JaapDanielse/VirtualPanel/wiki/DynamicDisplay-Channel)
<br>

### UnixTime 
When using "real time" in an application this channel provides the means to retrieve the current time from the panel. This results in a uint32_t (long) event on the same channel which contains the local Unix time code from the PC where the panel is running.The uint32_t is compatible with the standard Arduino TimeLib library. <br>
Reserved Channel: [UnixTime](https://github.com/JaapDanielse/VirtualPanel/wiki/UnixTime-Channel)
<br>

### Beep
Sounds a tone of the specified frequency on the PC (if audio is enabled)<br>
Uses the standard windows beep function to create tone.
The function can be activated by a void over the Beep channel which generates a 500 Hz tone during 400 ms.<br>
Activated with a int16_t the frequency is determined by it's value where the duration is still 400 ms.<br>
When activated with a long32_t value which packs both frequency and duration both can be controlled.<br>
Reserved Channel: [Beep](https://github.com/JaapDanielse/VirtualPanel/wiki/Beep-Channel)
<br>

### File Controls
Set of controls to open, create, read, write, clear and delete files<br>
Extended Control Description: [File Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/File-Controls)

### See also:
[Basic Examples A](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#button-a) (_button_)<br>
[Basic Examples B](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#slider-b) (_slider_)<br>
[Basic Examples C](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#dynamicdisplay-c) (_dynamic display_)<br>
[Basic Examples E](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#beep-e) (_beep_)<br>
[Basic Examples G](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#clock-g) (_clock_)<br>
[File Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/File-Controls)<br>
