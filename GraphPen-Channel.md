**GraphPen sets the color and thickness of GraphDrawLine and GraphDrawpixel**<br>


_Reserved to the [Graph Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|[Color](https://github.com/JaapDanielse/VirtualPanel/wiki/Color)| Changes line color. |
|[Pen size](https://github.com/JaapDanielse/VirtualPanel/wiki/Pen-size)| Changes line width. |

### Example:

```C
Panel.Send(GraphPen, "$2PX"); 
Panel.Send(GraphPen, "$GREEN"); 
```
### See also:

[Send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Send()-Function)<br>
[Graph Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel)<br>
[GraphDrawLine](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphDrawLine-Channel)<br>
[GraphDrawPixel](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphDrawPixel-Channel)<br>