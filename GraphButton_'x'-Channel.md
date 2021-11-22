**Controls visibility, text and color of buttons on the Graph Panel**<br>
The panel has 4 buttons with each their own channel (GarphButton_1 - GraphButton_4).
When clicked a button generates a (void) button channel event.

_Reserved to the [Graph Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|bool| Sets button visible. |
|string| Sets visible and changes button name text. |
|number| Sets visible and changes button name text. |
|[Color](https://github.com/JaapDanielse/VirtualPanel/wiki/Color)| Changes text color. |
|[Text size](https://github.com/JaapDanielse/VirtualPanel/wiki/Text-size)| Changes text size. |

**Receive** 

|Type|Description|
|:---------|:-----------------------|
|void| When button is clicked. |


### Example:

```C
Panel.send(GraphButton_1, "on\noff"); 
Panel.send(GraphButton_1, "$RED"); 

PanelCallback(vp_channel event) { 
  switch (event) { 
    case GraphButton_1:
      Panel.send(Display_1, "button 1 pressed");
      break;
    ...
  }
}
```

### See also:

[send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.send()-Function)<br>
[sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.sendf()-Function)<br>
[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback()-Function)<br>
[Graph Panel Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel-Controls)<br>
[Basic Examples I](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#static-graph-i)<br>
