**The MonitorFields (5) proivide a place to display additional information**<br>
The Fields can be made visible by sending data to them and set invisible by sending a bool false.

_Reserved to the [Graph Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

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
Panel.Sendf(MonitorField_1, F("Sensor value: %d//%d"), SensorValue, ValueCount ); 

Panel.Send(MonitorField_1, "Double click me!"); 

PanelCallback(event, type) { 
  switch (event) { 
    case MonitorField_1: 
      Panel.Send(MonitorField_2, "Field 1 double clicked"); 
      break; 
  } 
} 
```

### See also:

[Send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Send())<br>
[Sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Sendf())<br>
[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback())<br>
[MonitorInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MonitorInput_'x'-Channel)<br>
[MonitorInputLabel_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MonitorInputLabel_'x'-Channel)<br>
[MinMonitorInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MinMonitorInput_'x'-Channel)<br>
[MaxMonitorInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MaxMonitorInput_'x'-Channel)<br>

