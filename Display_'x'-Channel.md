**Controls visibility, text and color of displays on the main panel**<br>
The panel has 4 displays with each their own channel (Display_1 - Display_4).
Display 1 and 2 (on the right side) can be used over the full width of the display pane
(But than overlap Display_3 and _4). Displays 3 and 4 cover only half the width of the pane.<br>
<br>
When double clicked the displays generate a void event on their channel which can be used e.g.
to activate an input control.

_Reserved to the [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|bool| Controls Display visibility. |
|string| Sets visible and changes display text. |
|number| Sets visible and changes display text. |
|[Color](https://github.com/JaapDanielse/VirtualPanel/wiki/Color)| Changes text color. |
|[Text size](https://github.com/JaapDanielse/VirtualPanel/wiki/Text-size)| Changes text size. |

**Receive** 

|Type|Description|
|:---------|:-----------------------|
|void| When display is double clicked. |


### Example:

```C
Panel.Send(Display_1, "$BLACK"); 
Panel.Send(Display_1, "$SMALL"); 
Panel.Sendf(Display_1, F("Sensor value: %d//%d"), SensorValue, ValueCount ); 

Panel.Send(Display_1, "Double click me!"); 

PanelCallback(event, type) { 
  switch (event) { 
    case Display_2: 
      Panel.Send(Display_2, "Display 1 double clicked"); 
      break; 
  } 
} 
```

As shown for Display_1 the Sendf() function is particularly usefull for displaying (mutiple) values and text.
The F() macro helps reserving variable memory.<br> 


### See also:
[Send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Send())<br>
[Sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Sendf())<br>
[F() Macro](https://github.com/JaapDanielse/VirtualPanel/wiki/F()-Macro)<br>
[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback())<br>[PanelInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelInput_'x'-Channel)<br>
[PanelInputLabel_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelInputLabel_'x'-Channel)<br>
[MinPanelInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MinPanelInput_'x'-Channel)<br>
[MaxPanelInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MaxPanelInput_'x'-Channel)<br>
[Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)<br>