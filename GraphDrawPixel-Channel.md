**GraphDrawPixel draws a pixel on the indicated place and color.**<br>

_Reserved to the [Graph Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|void| Line start. |
|uint16_t*| Line point: 2x byte(x,y). |
|[Color](https://github.com/JaapDanielse/VirtualPanel/wiki/Color)| Changes pixel color. |
|[Draw Size](https://github.com/JaapDanielse/VirtualPanel/wiki/Draw-size)| Changes pixel size. |
` * Use helper function _Point() or _VPoint()`<br>


### Example:

```C
Panel.Send(GraphDrawPixel, _Point(X, Y)); 
```
### See also:

[Send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Send())<br>
[Sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Sendf())<br>
[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback())<br>
[Graph Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel)<br>