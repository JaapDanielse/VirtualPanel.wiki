**GraphValueCount**<br>

_Reserved to the [Graph Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|int16_t| Number of graph values (right to left) in the graph. |

` Default 100`<br>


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
[Graph Panel Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel-Controls)<br>
[Basic Examples H](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#rolling-graph-h)<br>
