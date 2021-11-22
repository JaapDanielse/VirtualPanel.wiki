**GraphText**<br>

_Reserved to the [Graph Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|void| Line start. |
|uint16_t*| Set text position on point: 2x byte(x,y).  |
|string| Text. |
|[Color](https://github.com/JaapDanielse/VirtualPanel/wiki/Color)| Sets (next) text color. |

` * Use helper function _Point() or _VPoint()`<br>

### Example:

```C
Panel.send(GraphText, "$WHITE"); 
Panel.send(GraphText, _Point(X, Y)); 
Panel.send(GraphText, "My Graph Text"); 
```
### See also:

[send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.send()-Function)<br>
[sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.sendf()-Function)<br>
[Color](https://github.com/JaapDanielse/VirtualPanel/wiki/Color)<br>
[Graph Panel Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel-Controls)<br>
[Basic Examples J](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#draw-j)<br>
