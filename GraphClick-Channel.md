**GraphClick, GraphRightClick, GraphDoubleClick**<br>

_Reserved to the [Graph Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Receive**

|Type|Description|
|:---------|:-----------------------|
|uint16_t*| Line point: 2x byte(x,y). |

` * Can be used directly with GraphDrawPixel or GraphDrawLine`<br>

### Example:

```C
void PanelCallback(vp_channel event) {
  switch (event) 
  {
    case GraphClick:
      Panel.send(GraphDrawPixel, Panel.vpr_uint); // set pixel
      Panel.send(GraphDrawLine, Panel.vpr_uint);  // draw line from pixel to pixel
      break;

    case GraphDoubleClick:
      Panel.send(Graph,"$CLEAR"); // clear graph pane.
      break;

    case GraphRightClick:
      Panel.send(GraphDrawLine); // start a new line.
      break;
    ...
  }
}
```
### See also:

[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback()-Function)<br>
[Panel Variables](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel-Variables)<br>
[_Point()](https://github.com/JaapDanielse/VirtualPanel/wiki/_Point()-Function)<br>
[Graph Panel Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel-Controls)<br>
[Basic Examples K](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#point-click-k)<br>

