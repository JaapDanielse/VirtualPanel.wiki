**Controls visibility and color of Led's on the main panel**<br>
The panel has 13 Led's with each their own channel (Led_1 - Led_13).

When clicked a button generates a (void) button channel event.
Sliders overlay with buttons. A set of three buttons can be replaced by a Slider.

_Reserved to the [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|bool| Sets Led's visibility. |
|[Color](https://github.com/JaapDanielse/VirtualPanel/wiki/Color)| Changes Led color. |

### Example:

`Panel.Send(Led_1, "$RED); `<br>

### See also:

[Send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Send())<br>
[Sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Sendf())<br>
[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback())<br>
[Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)<br>