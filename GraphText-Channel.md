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
Panel.Send(GraphText, "$WHITE"); 
Panel.Send(GraphText, _Point(X, Y)); 
Panel.Send(GraphText, "My Graph Text"); 
```
### See also:

[Send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Send()-Function)<br>
[Sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Sendf()-Function)<br>
[Graph Panel Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel-Controls)<br>
[Graph Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel)<br>