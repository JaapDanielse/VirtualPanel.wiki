**GraphDrawLine**<br>

_Reserved to the [Graph Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|void| Line start. |
|uint16_t*| Line point: 2x byte(x,y). |
|uint32_t**| Line: 4x byte (Fx,Fy,Tx,Ty). |

` * Use helper function _Point() or _VPoint()`<br>
`** Use helper function _Line() or _VLine()`<br>


### Example:

```C
Panel.Send(GraphDrawLine, _Line(FromX, FromY, ToX, ToY)); 

Panel.Send(GraphDrawLine); 
Panel.Send(GraphDrawLine, _Point(X1, Y1)); 
Panel.Send(GraphDrawLine, _Point(X2, Y2)); 
Panel.Send(GraphDrawLine, _Point(X3, Y3)); 
```
### See also:

[Send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Send())<br>
[Sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Sendf())<br>
[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback())<br>
[Graph Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel)<br>