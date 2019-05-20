**GraphCaption**<br>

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
Panel.Sendf(GraphCaption, "Average value %d", AverageValue); 
```
### See also:

[Send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Send())<br>
[Sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Sendf())<br>
[GraphText](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphText-Channel)<br>
[Graph Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel)<br>
[Graph Panel Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel-Controls)<br>