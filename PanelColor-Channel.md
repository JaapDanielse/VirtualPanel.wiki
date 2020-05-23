_VirtualPanel V1.1.0 - Under Construction_

**Controls color of the color bars on the main panel**<br>
The main panel has two colors bars and the graph panel one. The color of these bars can be controlled using the PanelColor channel. This allows to differentiate when using multiple panels. The Panel color can be set via a color string. Although the same names are used the actual colors are different from the led and text colors to match their function.

_Reserved to the [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|[Color](https://github.com/JaapDanielse/VirtualPanel/wiki/Color)| Changes Pannel color. |

### Example:
```C
Panel.send(PanelColor, "$RED");
```

### See also:

[send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.send()-Function)<br>
[Color](https://github.com/JaapDanielse/VirtualPanel/wiki/Color)<br>
[Main Panel Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel-Controls)<br>