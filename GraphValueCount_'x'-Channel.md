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
Panel.Send(GraphValueCount_1, 100); 
Panel.Send(GraphValue_1, "$BLUE"); 
Panel.Send(GraphValue_1, "$PX2"); 
Panel.Send(GraphValue_1, "$ROLLING"); 

while(1) {
  Panel.Send(GraphValue_1, random(0,255));
} 
```
### See also:

[Send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Send())<br>
[Sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Sendf())<br>
[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback())<br>
[Graph Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel)<br>