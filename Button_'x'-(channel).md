**Controls visibility, text and color of buttons on the main panel**<br>
The panel has 17 buttons with each their own channel (Button_1 - Button_17).
When clicked a button generates a (void) button channel event.
Sliders overlay with buttons. A set of three buttons can be replaced by a Slider.

_The Button__'x' _channels are reserved to the [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|bool| Sets button visible. |
|string| Sets visible and changes button name text. |
|number| Sets visible and changes button name text. |
|[Color](https://github.com/JaapDanielse/VirtualPanel/wiki/Color)| Changes text color. |
|[Text size](https://github.com/JaapDanielse/VirtualPanel/wiki/Text-size)| Changes text size. |

**Receive** 

|Type|Description|
|:---------|:-----------------------|
|void| When button is clicked. |


### Example:

`Panel.Send(Button_1, "on\noff"); `<br>
`Panel.Send(Button_1, "$RED); `<br>
<br>
`PanelCallback(event, type) {  `<br>
&nbsp;`switch (event) { //`<br>
&nbsp;&nbsp;`case Button_1:`<br>
&nbsp;&nbsp;&nbsp;`Panel.Send(Display_1, "button 1 pressed");`<br>
&nbsp;&nbsp;&nbsp;`break;`<br>
&nbsp;&nbsp;  `}`<br>
&nbsp;`}`<br>

### See also:

[Send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Send())<br>
[Sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Sendf())<br>
[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback())<br>
[Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)<br>