**Controls visibility and color of Led's on the main panel**<br>
The panel has 13 Led's with each their own channel (Led_1 - Led_13).
A led can me made visible or invisible by sending a boolean true or false.
The led color can be set via a color string.

_Reserved to the [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|bool| Sets Led visibility. |
|[Color](https://github.com/JaapDanielse/VirtualPanel/wiki/Color)| Changes Led color. |

### Example:
```C
Panel.send(Led_1, "$RED");
```

### See also:

[send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.send()-Function)<br>
[Color](https://github.com/JaapDanielse/VirtualPanel/wiki/Color)<br>
[Main Panel Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel-Controls)<br>
[Basic Examples A](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#button-a)<br>