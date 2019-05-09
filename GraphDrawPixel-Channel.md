**GraphDrawPixel draws a pixel on the indicated place and color.**<br>

_Reserved to the [Graph Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|void| Line start. |
|uint16_t*| Line point: 2x byte(x,y). |
|[Color](https://github.com/JaapDanielse/VirtualPanel/wiki/Color)| Sets (next) pixel color. |

` * Use helper function _Point() or _VPoint()`<br>


### Example:

```C
Panel.Send(GraphDrawPixel, "$YELLOW"); 
Panel.Send(GraphDrawPixel, _Point(X, Y)); 
```
### See also:

[Send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Send()-Function)<br>
[Sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Sendf()-Function)<br>
[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback()-Function)<br>
[Graph Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel)<br>