**The GraphLabels (5) provide a place to display additional information in the graph panel.**<br>
The labels can be associated with the actual graphs via a color bar which can be set by sending a color to the label.
The labels can be made visible by sending data to them and set invisible by sending a bool false.
The color be can be made invisible by sending a $OFF (color) string.

_Reserved to the [Graph Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|bool| Sets visible (true) or invisible (false). |
|string| Sets visible and changes display text. |
|number| Sets visible and changes display text. |
|[Color](https://github.com/JaapDanielse/VirtualPanel/wiki/Color)| Set color bar color*. |

`* Default white`<br>


### Example:

```C
Panel.sendf(GraphLabel_1, "Average value %d", AverageValue); 
```
### See also:

[send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.send()-Function)<br>
[sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.sendf()-Function)<br>
[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback())<br>
[Graph Panel Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel-Controls)<br>
[Basic Examples H](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#rolling-graph-h)<br>
