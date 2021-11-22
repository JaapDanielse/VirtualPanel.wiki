**Controls visibility, text and color of buttons on the main panel**<br>
The panel has 17 buttons with each their own channel (Button_1 - Button_17).
When clicked a button generates a (void) button channel event.
Sliders overlay with buttons. A set of three buttons can be replaced by a Slider.

_Reserved to the [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|bool| Sets button visible. |
|string| Sets visible and changes button name text. |
|number| Sets visible and changes button name text. |
|[Color](https://github.com/JaapDanielse/VirtualPanel/wiki/Color)| Changes text color. |
|[Text size](https://github.com/JaapDanielse/VirtualPanel/wiki/Text-size)| Changes text size. |
|[Repeat](https://github.com/JaapDanielse/VirtualPanel/wiki/Function-Strings)*| Sets Button to (not)repeat.|

`*` Default

**Receive** 

|Type|Description|
|:---------|:-----------------------|
|void| When button is clicked. |



### Example:

```C
Panel.send(Button_1, "on\noff"); 
Panel.send(Button_1, "$RED"); 

PanelCallback(vp_channel event) { 
  switch (event) { 
    case Button_1:
      Panel.send(Display_1, "button 1 pressed");
      break;
    ...
  }
}
```
### See also:

[send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.send()-Function)<br>
[sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.sendf()-Function)<br>
[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback()-Function)<br>
[Main Panel Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel-Controls)<br>
[Basic Examples A](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#button-a)<br>