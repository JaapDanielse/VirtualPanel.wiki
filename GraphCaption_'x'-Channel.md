**Provides standard text positions with easy access on the graph pane.**

There are two GraphCaptions _1 (top) and _2 (bottom)<br>
_Reserved to the [Graph Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|string| Sets visible and changes display text. |
|number| Sets visible and changes display text. |
|[Color](https://github.com/JaapDanielse/VirtualPanel/wiki/Color)| Changes text color*. |

`* Default white`<br>


### Example:

```C
Panel.sendf(GraphCaption_1, "Average value %d", AverageValue); 
```
### See also:

[send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.send()-Function)<br>
[sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.sendf()-Function)<br>
[GraphText](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphText-Channel)<br>
[Graph Panel Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel-Controls)<br>
[Basic Examples H](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#rolling-graph-h)<br>