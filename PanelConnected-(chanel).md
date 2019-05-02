**On connection the pannel generates a (void) PannelConnected event **<br>
This allows the arduino to initialize the pannel.<br>

_The MaxSlider__'x' _channels are reserved to the [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Receive** 

|Type|Description|
|:---------|:-----------------------|
|void| When connected. |


### Example:

`PanelCallback(event, type) {  `<br>
&nbsp;`switch (event) { //`<br>
&nbsp;&nbsp;`case PanelConnected:`<br>
&nbsp;&nbsp;&nbsp;`Panel.Sendf(Button_1, "on\noff");`<br>
&nbsp;&nbsp;&nbsp;`break;`<br>
&nbsp;&nbsp;  `}`<br>
&nbsp;`}`<br>


### See also:

[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback())