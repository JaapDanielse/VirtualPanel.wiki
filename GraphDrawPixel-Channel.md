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
Panel.send(GraphDrawPixel, "$YELLOW"); 
Panel.send(GraphDrawPixel, _Point(X, Y)); 
```
### See also:

[GraphDrawLine](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphDrawLine-Channel)<br>
[send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.send()-Function)<br>
[Color](https://github.com/JaapDanielse/VirtualPanel/wiki/Color)<br>
[Graph Panel Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel-Controls)<br>
[Basic Examples J](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#draw-j)<br>
