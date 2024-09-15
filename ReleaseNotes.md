### VirtualPanel Release 2.0.0 (September 2024)
_This version is NOT backward compatible with the previous version:_<br>
_The executable will NOT operate correctly on earlier Arduino implementations. Recompiling is nessecary.<br>
Recompiling previous Arduino implementations will compile without problem._<br> 

VirtualPanel library
* VirtualPanel can now be installed as a standard Arduino .zip library.
  . In the Arduino IDE select: Sketch->Include Library->Add .ZIP Library...
  . Select VirtualPanel.zip from your download location.
!! WHEN UPDATING an earlier version of VirtualPanel delete the myDocuments\Arduino\libraries\ArduinoPort directory and it's content

VirtualPanel Windows executable
* The VirtualPanel executable (just one file) is in the VirtualPanel\exe subdirectory.
* The VirtualPanel.exe is a portable application, you can place it anywhere.
* To add to the Start menu right click VirtualPanel.exe and select Pin to Start.
* VirtualPanel.exe is not code certified. 

See examples at: myDocuments\Arduino\libraries\VirtualPanel\examples
If you activate the VirtualPanel.exe after compiling and uploading an example sketch, it will connect automatically.


V2.0.0 Release notes
- Supporting SAMD (Arduino 0, - Zero, MKR) and RENESAS (UNOR4) (exclude non available program memory functions same as for SAM (DUE)).
- Beep is now asynchronous. Panel will not delay during beep.
- PanelSyncRequest allowed for PannelConnected channel to verify pannel connection.
- Harmonized data types event channel is now uint8_t everywhere, uint32 used for all 32 bit exports
- Redefine of the F() macro for SAM (DUE), SAMD (Arduino 0, - Zero, MKR) and RENESAS (UNOR4) architecture.
- Suppressed unwanted/unjust -Wformat-overflow and -Wformat (printf) warnings for SAM architecture. 
- Message log screen formatting improved by setting tab values.
- Message errors are shown in the message log.
- Message errors are indicated in the connect led with an orange color.
- Corrected send message data format in the message log format to readable form.
- The String message format is changed to include the string lenght. Incomplete strings are detected and discarded.
- The Float message format is changed from a string to an actual short float binary format in hex.
- Monitor panel "hold" status will be set to resume on reset.
- PanelInput(1..2), MonitorInput_(1..6) and GraphInput(1..5) sending a boolean "false" will hide the input if visible.
- Application title font(style) set to default on reset.
- MonitorLog "File" now written without extra LF
- OpenFile(1..4) can now be used as void to open file via dialog
- Comm button (top left next to the drop down) can now also stop the comm search
- Command string property speed={speed value} to work on a set speed must be same as Panel.begin({speed value}) in the sketch.
- Added begin(HardwareSerial, Speed) overload to support Arduino Zero Native USB port: Panel.begin(SerialUSB) (speed optional).
- Command string property port=COMx to search for the designated port only.
- ArduinoPort library combined in VirtualPanel library folder. Only the VirtualPanel folder remains.
- ArduinoPort DLL combined in VirtualPanel.exe. Only the .exe file remains.
- R-ArduinoPort-Relay sketch adapted to work with combined VP and AP libraries
- Moved to .NET Framework 4.8

V2.0.0 is NOT backward compatible: the executable will not operate correctly on earlier Arduino compiled implementations.
Recompiling Arduino and re-uploding existing implementations, however, will work unchanged.

VirtualPanel V2.0.0 was built with Visual studio 2022 - 17.8.3 / .NET Framework 4.8
Testing of the Arduino code was done using Arduino 2.3.1 IDE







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





