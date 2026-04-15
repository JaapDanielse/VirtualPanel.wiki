**The MonitorFields (5) proivide a place to display additional information**<br>
The Fields can be made visible by sending data to them and set invisible by sending a bool false.

_Reserved to the [Monitor Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Monitor-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|bool| Sets visible (true) or invisible (false). |
|string| Sets visible and changes field text. |
|number| Sets visible and changes field text. |

**Receive** 

|Type|Description|
|:---------|:-----------------------|
|void| When display is double clicked. |


### Example:

```C
Panel.sendf(MonitorField_1, "Sensor value: %d//%d", SensorValue, ValueCount ); 

Panel.send(MonitorField_1, "Double click me!"); 

PanelCallback(vp_channel event) { 
  switch (event) { 
    case MonitorField_1: 
      Panel.send(MonitorField_2, "Field 1 double clicked"); 
      break; 
    ...
  } 
} 
```

### See also:

[send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.send()-Function)<br>
[sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.sendf()-Function)<br>
[MonitorInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MonitorInput_'x'-Channel)<br>
[Basic Examples D](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#monitor-and-info-d)<br>
