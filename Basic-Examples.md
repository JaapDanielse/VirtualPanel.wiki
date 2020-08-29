

### Tutorial
These examples have been set up as a small tutorial to guide you trough the basics.
Hence the letters. Horizontal bars indicate sections where the examples build on the previous ones.

### Processor Architecture trouble
In the examples you see explicit types like int16_t, uint32_1 and even (bool)true. This is done to allow these examples to
run properly on other processor architectures than the "standard" AVR which is used in UNO, Nano, Mega...<br>
When running on AVR you can simply type int for int16_t and unsigned int for uint16_t, long for int32_t etc. <br>
The same applies for omitting the F() macro and not using the _FString() which cannot be used in the SAM architecture
used in the DUE. A separate example is added to demonstrate these functions.<br>

### Button (A)
A very basic example just to demonstrate how the basics work.
The main components:
* Including the library (`#include "VirtualPanel.h"`)
* Initializing the panel communications (`Panel.Init();`)
* Receiving data (`Panel.Receive();` and `PannelCallback();`)
* Setting up the panel layout (`PannelConnected `(event))
* Sending data to the panel (`Panel.send();` using `ApplicationName, Display_1, Button_3, Led_1` (channels))
The panel itself just has one button which controls the "process" which is just generating a random number which is displayed on one of the panel's displays.

[Application Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Application-Controls),
[Main Panel Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel-Controls),
[Panel.begin()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Init()-Function),
[Panel.receive()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Receive()-Function),
[PanelConnected](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelConnected-Channel),
[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback()-Function),
[Panel.send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.send()-Function),
[ApplicationName](https://github.com/JaapDanielse/VirtualPanel/wiki/ApplicationName-Channel),
[Button_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/Button_'x'-Channel),
[Led_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/Led_'x'-Channel),
[Display_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/Display_'x'-Channel)


### Slider (B)
Extends the Button example with a slider which controls a multiplication factor.<br>
New components:<br>
* Setting a slider control name ( `Slider_1` (channel))
* Setting a slider max value ( `MaxSlider_1` (channel))
* Getting a value from a slider ( `Panel.vpr_int` (panel public var))

[Slider_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/Slider_'x'-Channel), 
[MaxSlider_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MaxSlider_'x'-Channel),
[Panel.sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.sendf()-Function)


### DynamicDisplay (C)
Maybe at first glance a bit of a strange construction, but born out of experience.
Reading sensor data and sending it to a display often is real fast and can threaten to congest your USB-serial connection.
The DynamicDisplay construction is a timed event that request a display update from the Panel Application.<br>
New components:<br>
* Activating Dynamic display (`DynamicDisplay` (channel))
* Receiving and handling  Dynamic display request(`DynamicDisplay` (event))
A similar construction for static events (changes because of a button clicked or a slider moved can be caught
in a standard pattern. 
* See the `StaticChange();` function call in PannelCallback()

[DynamicDisplay](https://github.com/JaapDanielse/VirtualPanel/wiki/DynamicDisplay-Channel)

### Monitor and Info (D)
VirtualPanel has an extra panel called monitor providing extra 
display space. It comes particularly handy when debugging.
In the monitor panel is also a scrollbox for logging-like purposes.
New components:<br>
* Activating The monitor panel (`Monitor` (channel))
* Sending data to a monitor field (`MonitorField_1` (channel))
* Sending data to the monitor log panel (`MonitorLogPanel` (channel))
* Activating The monitor panel (`DynamicDisplay` (channel))

The info panel is to provide info on the experiment
(function, which pins are used for what etc.)
* Activating The Info panel (`Info` (channel))
* Setting the Info Panel Title (`InfoTitle` (channel)) also clears the text
* Sending textlines Info text field (`InfoText` (channel))

Sending a valid url results in a link.<br.

[Monitor Panel Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Monitor-Panel-Controls),
[Monitor](https://github.com/JaapDanielse/VirtualPanel/wiki/Monitor-Channel),
[MonitorField_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MonitorField_'x'-Channel),
[MonitorLogPanel](https://github.com/JaapDanielse/VirtualPanel/wiki/MonitorLogPanel-Channel),
[Info-Panel-Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Info-Panel-Controls),
[Info](https://github.com/JaapDanielse/VirtualPanel/wiki/Info-Channel),
[InfoTitle](https://github.com/JaapDanielse/VirtualPanel/wiki/InfoTitle-Channel),
[InfoText](https://github.com/JaapDanielse/VirtualPanel/wiki/InfoText-Channel)

***

### Beep (E)
Beep allows you to create a sound with a specified frequency and duration.<br>
New components:<br>
* Invoking a sound using (`Beep` (channel))

[Beep](https://github.com/JaapDanielse/VirtualPanel/wiki/Beep-Channel)

### Input (F)
Extends the Beep example by using an Input to set the frequency and duration.
Input provides a way to type in a value or text and send it to the Arduino.<br>
New components:<br>
* Initializing an Input using (`PanelInput_1` (channel))
* Setting a label on the input using (`PanelInputLabel_1`(channel))
* Setting minimum and maximum input value using (`MinPanelInput` and `MaxPanelInput` (channels))

[PanelInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelInput_'x'-Channel),
[PanelInputLabel_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelInputLabel_'x'-Channel),
[MinPanelInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MinPanelInput_'x'-Channel),
[MaxPanelInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MaxPanelInput_'x'-Channel),

***

### Clock (G)
Bit of a side-step to demonstrate the use of the real time in a Sketch using VirtualPanel as time source. The Time library can be downloaded from  [Time Arduino Libraries](https://www.arduinolibraries.info/libraries/time) <br>
New components:<br>
* Requesting a Unix timestamp (`UnixTime` (channel))
* Receiving and using a Unix timestamp using (`UnixTime` (channel) and `TimeLib.h` (library))

[UnixTime](https://github.com/JaapDanielse/VirtualPanel/wiki/UnixTime-Channel)

***

### Rolling Graph (H)
This example demonstrates how to setup the graph panel and export (sensor) data to the graph.

New components:<br>
* Setup graph grid
* define the number of values in a graph
* Setting the graph color
* Setting the graph line width
* Write text to the Graph captions
* Send values to a graph

[Graph Panel Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel-Controls),
[Graph](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Channel),
[GraphGrid](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphGrid-Channel),
[GraphValue_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphValue_'x'-Channel),
[GraphValueCount_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphValueCount_'x'-Channel),
[GraphCaption_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphCaption_'x'-Channel),
[GraphLabel_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphLabel_'x'-Channel)

### Static Graph (I)
This example demonstrates the static graph which only renders after receiving all values.<br>
New components:<br>
* Setup static graph
* sending values to a static graph

[GraphValue_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphValue_'x'-Channel),
[GraphButton_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphButton_'x'-Channel)

***

### Draw (J)
Draw lines and pixels on the graph panel. <br>
New components:<br>
* Send a point
* Send a line
* Send a line from points

[GraphDrawPixel](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphDrawPixel-Channel),
[GraphDrawLine](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphDrawLine-Channel),
[GraphText](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphText-Channel)

### Point Click (K)
Receive mouse click positions in the sketch.

New components:<br>
* Setup to receive a mouse click, a mouse right click and a double click
* Receive and handle a mouse clickpoint.

[GraphClick](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphClick-Channel),
[GraphRightClick](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphClick-Channel),
[GraphDoubleClick](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphClick-Channel)

***

### FMacro (L)
Duplicate of D-Monitor-Info but using the F() macro.<br>
_This example will not work on Arduino Due._<br>
If you compare the Global variable bytes this sketch will use approximately 18% where D-Monitor-Info will use 34%

New components:<br>
* Panel.sendf() in combination with the F() macro `Panel.sendf(F("Value %d"), Value);`

[F() Macro](https://github.com/JaapDanielse/VirtualPanel/wiki/F()-Macro)

***

### WriteFile (M)
Opens or create and open a file using a file dialog, clear the file (if it already existed) and write text to it.<br>
Delete the file when done.<br>
This sketch opens the file passing the desired filetype (extention) to the dialog.<br>

New components:<br>
[OpenFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/OpenFile_'x'-Channel),
[WriteLineFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/WriteLineFile_'x'-Channel),
[ClearFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/ClearFile_'x'-Channel),
[DeleteFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/DeleteFile_'x'-Channel),


### ReadFileClassic (N)
 _Under construction - VirtualPanel V1.2.0_<br>
Read a file using PanelCallback(). 
Opens an existing file in the sketch directory and displays the content in the monitor log screen.
This example opens the file using the dialog but passing the expected name.<br>

New components:<br>
[ReadLineFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/ReadLineFile_'x'-Channel), 


### ReadFileSync (O)
 _Under construction - VirtualPanel V1.2.0_<br>
Read a file using PanelSyncRequest(). This provides a simpler way to read a file, 
especially when using designated sections of a file.<br>
The sketch has the same functionality as ReadFileClassic: It opens an existing file in the sketch directory and displays the content in the monitor log screen.<br>
This example opens the file without a dialog using the /f switch.<br>

New components:<br>
[PanelSyncRequest()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelSyncRequest()-Function)


### FileDraw (P)
 _Under construction - VirtualPanel V1.2.0_<br>
Example extending Point Click (K) to save a drawing in a file and read the drawing from a file.<br>
The example also shows how to position read and write to edit the drawing by deleting the last entry.<br>

New components:<br>
[ReadLineFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/ReadLineFile_'x'-Channel) - to a position, 
[WriteLineFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/WriteLineFile_'x'-Channel) - to a position.


***

### AVR (M)
A set of showcases / examples to demonstrate how far you can take the panel<br>
These only work on the AVR processor architecture  (UNO, Nano, Mega...)<br>
Each example has it's own wiki page:<br>
[Signal Generator](https://github.com/JaapDanielse/VirtualPanel/wiki/Signal-Generator-Example),
[Frequency Counter](https://github.com/JaapDanielse/VirtualPanel/wiki/Frequency-Counter-Example),
[Oscilloscope](https://github.com/JaapDanielse/VirtualPanel/wiki/Oscilloscope-Example),
[Logic Analyzer](https://github.com/JaapDanielse/VirtualPanel/wiki/Logic-Analyzer-Example),
[4 Channel Voltmeter](https://github.com/JaapDanielse/VirtualPanel/wiki/4-Channel-Voltmeter-Example)

***

### ArduinoPortRelay (N)
Two examples demonstrating comunication between two Arduino's using the ArduinoPort library which
also provides the communication functions in VirtualPanel.<br>
[ArduinoPort Relay](https://github.com/JaapDanielse/VirtualPanel/wiki/ArduinoPort-Relay)

***

### Files (O)
 _Obsolete from - VirtualPanel V1.2.0_<br>
Create and write a new file and copy it to another file<br>
See also File Draw (P).<br>

New components:<br>
[OpenFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/OpenFile_'x'-Channel),
[OpenFileDialogTitle_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/OpenFileDialogTitle_'x'-Channel),
[ReadLineFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/ReadLineFile_'x'-Channel),
[WriteLineFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/WriteLineFile_'x'-Channel),
[ClearFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/ClearFile_'x'-Channel),
[DeleteFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/DeleteFile_'x'-Channel)

