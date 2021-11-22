**The GraphValue_'x' channels pass values to each of the 5 graphs**<br>
A value is always a byte (0-255) where 0 is the bottom of the screen and 255 is the top.<br>
Using GraphValue you can also set the type of Graph. 
Rolling - creates a graph where the values move from right to left.  A continuous steam of values creates a constant moving graph.<br>
Static  - create a graph which is only displayed after all points (set with GraphValueCount) are received.

_Reserved to the [Graph Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|byte| Graph Value (0-255). |
|[Color](https://github.com/JaapDanielse/VirtualPanel/wiki/Color)| Changes graph line color. |
|[Pen size](https://github.com/JaapDanielse/VirtualPanel/wiki/Pen-size)| Changes line size. |
|Type| Determine type of Graph "$ROLLING"* or "$STATIC". |
|Clear| "$CLEAR" Clear sent values. |

` * Default`<br>


### Example:

```C
Panel.send(GraphValueCount_1, 100); 
Panel.send(GraphValue_1, "$BLUE"); 
Panel.send(GraphValue_1, "$PX2"); 
Panel.send(GraphValue_1, "$ROLLING"); 

while(1) {
  Panel.send(GraphValue_1, random(0,255));
} 
```
### See also:

[send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.send()-Function)<br>
[Color](https://github.com/JaapDanielse/VirtualPanel/wiki/Color)<br>
[Pen Size](https://github.com/JaapDanielse/VirtualPanel/wiki/Pen-Size)<br>
[Graph Panel Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel-Controls)<br>
[Basic Examples H](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#rolling-graph-h)<br>
[Basic Examples I](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#static-graph-i)<br>