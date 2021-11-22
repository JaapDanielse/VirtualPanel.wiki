**With GraphDrawLine you can draw lines on the graph pane.**<br>
There are two ways to draw a line, one by drawing a line from point to point in one operation.
The other to draw a multi point line from point to point.
For the first method a helper function _Line() is available.
This function uses 4 bytes (Xfrom, Yfrom, Xto, Yto) as input and has an unsigned int32 (long) as result. 
For the second method is a helper function _Point() this takes 2 bytes (X, Y) as input and an unsigned int16 as 
result. 
Since there is a difference between value level and point coordinate values range from 0 to 255 vertically and 0 to ValueCount horizontally. Coordinates are 0-220 vertically and 0-255 horizontally.
Two additional function _VLine() and _VPoint() map the Y values to GraphValue values to match the vertical difference is in aspect ratio. 

_Reserved to the [Graph Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|void| Line start. |
|uint16_t*| Line point: 2x byte(x,y). |
|uint32_t**| Line: 4x byte (Fx,Fy,Tx,Ty). |
|[Color](https://github.com/JaapDanielse/VirtualPanel/wiki/Color)| Changes pixel color. |
|[Pen Size](https://github.com/JaapDanielse/VirtualPanel/wiki/Pen-size)| Changes pixel size. |

` * Use helper function _Point() or _VPoint()`<br>
`** Use helper function _Line() or _VLine()`<br>


### Example:

```C
Panel.send(GraphDrawLine, _Line(FromX, FromY, ToX, ToY)); 

Panel.send(GraphDrawLine); 
Panel.send(GraphDrawLine, _Point(X1, Y1)); 
Panel.send(GraphDrawLine, _Point(X2, Y2)); 
Panel.send(GraphDrawLine, _Point(X3, Y3)); 
```
### See also:

[send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.send()-Function)<br>
[GraphDrawPixel](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphDrawPixel-Channel)<br>
[Color](https://github.com/JaapDanielse/VirtualPanel/wiki/Color)<br>
[Graph Panel Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel-Controls)<br>
[Basic Examples J](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#draw-j)<br>
