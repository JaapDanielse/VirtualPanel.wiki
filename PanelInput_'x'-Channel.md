**Controls visibility, of PanelInputs on the main panel**<br>
The panel has 2 Inputs each with their own channel (Input_1 - Input_2).<br>
These allow input of numbers or text. Using additional channels the input label, minimum - and maximum values or string lenght can be set.<br>
The inputs each overlap two Main Panel Displays: <br>
Input_1:  Display_1 and _3<br> 
Input_2:  Display_2 and _4<br>

![](https://user-images.githubusercontent.com/21175753/57162018-5313e400-6ded-11e9-82d9-61e0c334519f.png)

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