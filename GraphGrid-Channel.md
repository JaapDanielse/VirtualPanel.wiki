**GraphGrid draws a grid on the graph pane.**<br>
The grid can be used with both graph an draw functions.
The sizing of the grid is in vertical sections. A value of 10 means ten vertical sections. 
The horizontal sections are calculated to keep the grid sections as square as possible.
As a rule of thumb they are 1.2 x the vertical. So 5 vertical means 6 horizontal.<br>

_Reserved to the [Graph Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|bool| Sets grid visiblity. |
|int16_t| Sets the number of vertical grid sections. |

### Example:

```C
Panel.send(GraphGrid, 5); 
```
### See also:

[send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.send()-Function)<br>
[Graph Panel Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel-Controls)<br>
[Basic Examples H](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#rolling-graph-h)<br>
