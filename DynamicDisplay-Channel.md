**Setup (send) and request (receive) a display updates for dynamic values (sensor input, process status) from the panel**<br>
The DynamicDisplay event requests updates at a configurable regular interval<br>
Where updating from a process or sensor retrieval can be so fast that the comunication gets congested 
DynamicDisplay requests an update at a suitable pace.<br>
<br>

_Reserved to the [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|bool| Switches DynamicDisplay event generation on or off. |
|int16_t| Sets the event interval in ms.* |
|ulong32_t| Sounds specified frequency during specified time. |<br>
* Default 250 ms.

**Receive**

|Type|Description|
|:---------|:-----------------------|
|void| Request for display update. |

### Example:

```C
Panel.Send(DynamicDisplay, 100);

PanelCallback(event, type) {
  switch (event) {
    case DynamicDisplay:
      Panel.Sendf(Display_1, "Sensor value: %d", SensorValue);
      break;
  }
}
```

### See also:

[Send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Send())<br>
[Sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Sendf())<br>
[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback())<br>
[Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)<br>