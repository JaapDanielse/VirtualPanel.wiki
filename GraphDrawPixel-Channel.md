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

[GraphDrawLine](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphDrawLine-Channel)<br>
[Send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Send()-Function)<br>
[Graph Panel Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel-Controls)<br>
[Graph Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel)<br>