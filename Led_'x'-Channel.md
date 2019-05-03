**Controls visibility and color of Led's on the main panel**<br>
The panel has 13 Led's with each their own channel (Led_1 - Led_13).
A led can me made visible or invisible by sending a boo true or false.
The led color can be set via a color string.

_Reserved to the [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|bool| Sets Led visibility. |
|[Color](https://github.com/JaapDanielse/VirtualPanel/wiki/Color)| Changes Led color. |

### Example:

`Panel.Send(Led_1, "$RED"); 
    Panel.Send(Led_1, "$RED"); 
`<br>

### See also:

[Send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Send())<br>
[Sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Sendf())<br>
[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback())<br>
[Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)<br>