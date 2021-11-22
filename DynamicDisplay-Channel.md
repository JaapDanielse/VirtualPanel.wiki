**Setup (send) and request (receive) a display updates for dynamic values (sensor input, process status) from the panel**<br>
The DynamicDisplay event requests updates at a configurable regular interval<br>
Where updating from a process or sensor retrieval can be so fast that the communication gets congested, 
DynamicDisplay requests an update at a suitable pace.<br>
<br>

_Reserved to the [Application Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Application-Controls)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|bool| Switches DynamicDisplay event generation on or off. |
|int16_t| Sets the event interval in ms.* |

` * Default 250 ms.`

**Receive**

|Type|Description|
|:---------|:-----------------------|
|void| Request for display update. |

### Example:

```C
Panel.Send(DynamicDisplay, 100);

PanelCallback(vp_channel event) {
  switch (event) {
    case DynamicDisplay:
      Panel.sendf(Display_1, "Sensor value: %d", SensorValue);
      break;
    ...
  }
}
```

### See also:

[Panel.send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.send()-Function)<br>
[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback()-Function)<br>
[Application Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Application-Controls)<br>
[Basic Examples C](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#dynamicdisplay-c)<br>