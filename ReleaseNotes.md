### V1.5.1 Release notes (April 2022)
_This version is backward compatible with the previous version:_<br>
_The executable will operate correctly on earlier Arduino implementations.<br>
Recompiling Arduino implementations will compile unchanged._<br> 

* Panel.delay() now accepts 0 as value to detect panel activity.

_VirtualPanel V1.5.1 was built with Visual studio 2019 - 16.9.5 / .NET Framework 4.7.2<br>_
_Testing of the Arduino code was done using Arduino 1.8.19 IDE<br>_

### V1.5.0 Release notes (March 2022)
_Backward compatible_<br>

* Added $LBLUE, $DBLUE and $DPURPLE colors to enable creating a scale. N.B. Not available as panel color.
* Added $8PX and $16PX to draw really fat lines circles and pixels
* Quick reference updated.

_VirtualPanel V1.5.0 was built with Visual studio 2019 - 16.9.5 / .NET Framework 4.7.2<br>_
_Testing of the Arduino code was done using Arduino 1.8.19 IDE<br>_

### V1.4.0 Release notes (January 2022)
_Backward compatible_<br>

* Added ATmega32U4 (Leonardo / Micro / Esplora) support (DTR control). Note: Reset not available.
* Added S-MultiPanel example to demonstrate panel reset use. 
* Added $7PT, $9PT and $11PT for buttons.
* Added $11PT and $13PT for displays. 
* Bugfix: Discard cross on inputs not always available in newer Windows distributions. Replaced by unicode char.
* Bugfix: Solved declaration mismatch for event in VirtualPanel.h and in ArduinoPort.h now both uint16_t.
* Bugfix: Solved warnings on PanelTest (not in release package) added workaround for use with DUE.
* Bugfix: Reset and reconnect of ESP8266 corrected. (RTS control).
* Quick reference updated.

_VirtualPanel V1.4.0 was built with Visual studio 2019 - 16.9.5 / .NET Framework 4.7.2<br>_
_Testing of the Arduino code was done using Arduino 1.8.19 IDE_<br>

### V1.3.1 Release notes (September 2021)
_Backward compatible_<br>

* Bugfix: $DELETE for GraphDrawLine not working ($DEL did). Now both work.
* Bugfix: $DEL(ETE) for GraphDrawCircle did not work at all.
* Bugfix: Display_3 and _4 set to front actively when needed.

_Visual studio 2019 / .NET Framework 4.7.2 - Arduino IDE 1.8.16_<br>

### V1.3.0 Release notes (January 2021)
_Backward compatible_<br>

* Button_1 .. 17 can be set to repeat.
* Bugfix: Input edit color reset on new input value.
* QuickReference (VirtualPanel\extras) is updated to include the added functionality.

_Visual studio 2019 / .NET Framework 4.7.2 - Arduino IDE 1.8.13_<br>

### V1.2.1 Release notes (October 2020)
_Backward compatible_<br>
* Bugfix for OpenFile_2, 3 and 4 which now also create the selected file (if not existent) after dialog.
* Display_3 and 4 slightly longer.
* Inputs now (also) respond to Enter as send and Esc as discard.

_Visual studio 2019 / .NET Framework 4.7.2 - Arduino IDE 1.8.13_<br>

### V1.2.0 Release notes (September 2020)
_Backward compatible_<br>
* Added PanelSyncRequest() function for ReadLineFile_x and UnixTime.
* Replaced O-Files eaxample with M-WriteFile, N-ReadFileClassic, O-ReadFileSync and P-FileDraw examples.
* All examples have been checked for compiler warnings and corrected where necessary.
* Bugfix for simultaneously activated file dialogs.
* Bugfix to support 60 char line size for read.
* Bugfix for DrawPixel pen size.
* Removed (obsolete) reset button from message log panel.
* Slider label now two lines.
* Added $xPT (6,8,10,12,14,16PT) button point sizes, displays (10,12,14,16,18PT) point sizes.
* QuickReference (VirtualPanel\extras) is revised correcting errors and updated to include the added functionality.

_Visual studio 2019 / .NET Framework 4.7.2 - Arduino IDE 1.8.12_<br>

### V1.1.0 Release notes (June 2020)
_Backward compatible_<br>
* Added File-IO, allow reading and writing files on the PC.
* Added PanelColor channel, set color of the pannel collor bars to differentiate experiments. 
* Added Inputs on Graph Labels, allow to use inputs on the graph labels similar to the inputs on the monitor labels.
* Input handling improved, input colors change when editing, on discard old value is reset.
* Added $SMALL for Buttons. 
* Added GraphDrawCircle channel and _Circle and _VCircle functions allowing to draw circles and circle sections.
* Added _FString() overload with user buffer param. This is needed when more float values are used in one string.
* Added additonal examples, improved existing examples.
* Made auxillary windows (Monitor, Graph etc.) keep their relative positions when moving the main window.
* Made $BIG for buttons bigger.
* Slider operation for values higher than 1110 corrected.
* Fixed connection hangup problem when existing com port or bluetooth port is present.
* Info Panel now handles unicode characters.
* Setting graph label invisible also makes color bar invisible.
* Corrected string length setting on Monitor inputs.
* QuickReference (VirtualPanel\extras) is revised correcting errors and updated to include the added functionality.

_Visual studio 2019 / .NET Framework 4.7.2 - Arduino IDE 1.8.12_<br>

### V1.0.3 Release notes (July 2019)
_With the exception of the MonitorLog channel name change, backward compatible_<br>
* Changed MonitorLogPanel to MonitorLog.
* Added $CLEAR on MonitorLog.

_Visual studio 2017 / .NET Framework 4.6.1 - Arduino IDE 1.8.8_<br>

### V1.0.2 Release notes (June 2019)
_Backward compatible_<br>
* Small corrections in examples and test. Fixes for small bugs in panel. Inputs, reset.

_Visual studio 2017 / .NET Framework 4.6.1 - Arduino IDE 1.8.8_<br>

### V1.0.1 Release notes (June 2019)
_Backward compatible_<br>
* ArduinoPort now a separate Arduino library (included in package).
* Using streaming object to allow different types of serial port.
* ArduinoPortRelay example added.

_Visual studio 2017 / .NET Framework 4.6.1 - Arduino IDE 1.8.8_<br>

### V1.0.0 Release notes (May 2019)
* Initial release.

_Visual studio 2017 / .NET Framework 4.6.1 - Arduino IDE 1.8.8_<br>





