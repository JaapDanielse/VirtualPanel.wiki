**With GraphDrawLine you can draw lines on the graph pane.**<br>
There are two ways to draw a line, one by drawing a line from point to point in one operation.
The other to draw a multi point line from point to point.
For the first method a helper function _Line() is available.
This function uses 4 bytes (Xfrom, Yfrom, Xto, Yto) as input and a unsigned int32 (long) as result. 
For the second method is a helper function _Point() this takes 2 bytes (X, Y) as input at a unsigned int16 as 
result. 
Two additional function _VLine() and _VPoint() map the Y values to GraphValue values to match the difference is in aspect ratio. 

_Reserved to the [Graph Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|void| Line start. |
|uint16_t*| Line point: 2x byte(x,y). |
|uint32_t**| Line: 4x byte (Fx,Fy,Tx,Ty). |
|[Color](https://github.com/JaapDanielse/VirtualPanel/wiki/Color)| Changes pixel color. |
|[Draw Size](https://github.com/JaapDanielse/VirtualPanel/wiki/Draw-size)| Changes pixel size. |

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
[GraphPen](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphPen-Channel)<br>
[GraphDrawLine](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphDrawLine-Channel)<br>
[GraphDrawPixel](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphDrawPixel-Channel)<br>
[GraphClick](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphClick-Channel)<br>
[GraphRightClick](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphClick-Channel)<br>
[GraphDoubleClick](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphClick-Channel)<br>
[Graph Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel)<br>
