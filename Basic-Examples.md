

### Tutorial
These examples have been set up as a small tutorial to guide you trough the basics.
Hence the letters. Horizontal bars indicate sections where the examples build on the previous ones.

### Button (A)
A very basic example just to demonstrate how the basics work.
The main components:
* Including the library (`#include "VirtualPanel.h"`)
* Initializing the panel communications (`Panel.Init();`)
* Receiving data (`Panel.Receive();` and `PannelCallback();`)
* Setting up the panel layout (`PannelConnected `(event))
* Sending data to the panel (`Panel.Send();` using `ApplicationName, Display_1, Button_3, Led_1` (channels))
The panel itself just has one button which controls the "process" which is just generating a random number which is displayed on one of the panel's displays.

[Application Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Application-Controls),
[Main Panel Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel-Controls),
[Panel.Init()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Init()-Function),
[Panel.Receive()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Receive()-Function),
[PanelConnected](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelConnected-Channel),
[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback()-Function),
[Panel.Send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Send()-Function),
[ApplicationName](https://github.com/JaapDanielse/VirtualPanel/wiki/ApplicationName-Channel),
[Button_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/Button_'x'-Channel),
[Led_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/Led_'x'-Channel),
[Display_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/Display_'x'-Channel)


### Slider (B)
Same application as Button but extend with a slider which controls a multiplication factor.<br>
New components:<br>

* [Slider_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/Slider_'x'-Channel)
* [MaxSlider_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MaxSlider_'x'-Channel)


### DynamicDisplay (C)
* [DynamicDisplay](https://github.com/JaapDanielse/VirtualPanel/wiki/DynamicDisplay-Channel)

***

### Monitor and Info (D)
* [Monitor Panel Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Monitor-Panel-Controls)
* [Monitor](https://github.com/JaapDanielse/VirtualPanel/wiki/Monitor-Channel)
* [MonitorField_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MonitorField_'x'-Channel)
* [MonitorLogPanel](https://github.com/JaapDanielse/VirtualPanel/wiki/MonitorLogPanel-Channel)
* [Info-Panel-Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Info-Panel-Controls)
* [Info](https://github.com/JaapDanielse/VirtualPanel/wiki/Info-Channel)
* [InfoTitle](https://github.com/JaapDanielse/VirtualPanel/wiki/InfoTitle-Channel)
* [InfoText](https://github.com/JaapDanielse/VirtualPanel/wiki/InfoText-Channel)

***

### Beep (E)
* [Beep](https://github.com/JaapDanielse/VirtualPanel/wiki/Beep-Channel)

### Input (F)
* [PanelInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelInput_'x'-Channel)
* [PanelInputLabel_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelInputLabel_'x'-Channel)
* [MinPanelInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MinPanelInput_'x'-Channel)
* [MaxPanelInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MaxPanelInput_'x'-Channel)

***

### Clock (G)
* [UnixTime](https://github.com/JaapDanielse/VirtualPanel/wiki/UnixTime-Channel)

***

### Rolling Graph (H)
* [Graph Panel Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel-Controls)
* [Graph](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Channel)
* [GraphGrid](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphGrid-Channel)
* [GraphValue_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphValue_'x'-Channel)
* [GraphValueCount_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphValueCount_'x'-Channel)
* [GraphCaption_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphCaption_'x'-Channel)
* [GraphLabel_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphLabel_'x'-Channel)
* [GraphButton_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphButton_'x'-Channel)

### Static Graph (I)
* [GraphValue_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphValue_'x'-Channel)

***

### Draw (J)
* [GraphDrawPixel](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphDrawPixel-Channel)
* [GraphDrawLine](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphDrawLine-Channel)
* [GraphText](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphText-Channel)

### Point Click (K)
* [GraphClick](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphClick-Channel)
* [GraphRightClick](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphClick-Channel)
* [GraphDoubleClick](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphClick-Channel)


