**Sets the maximum value or string length of the MonitorInputs on the Monitor panel**<br>
The panel has 6 Inputs each with their own channel (MonitorInput_1 - MonitorInput_6).<br>
The MaxMonitorInput_'x' sets the maximum value or string length for their corresponding MonitorInput_'x'.<br>

![image](https://user-images.githubusercontent.com/21175753/57720772-d4d3ff00-7682-11e9-8c0e-7fc01831823c.png)<br>

The input maintains the type sent to it and checks if the value is valid for its type and the specified Minimum and Maximum value.<br>
When a value is invalid the value it is displayed in red.<br>

_Reserved to the [Monitor Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Monitor-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|number*| Sets input minimum value. |
|int16_t| For text input, sets input minimal string lenth. |

` * Any type capable of containing the desired minimum value`<br>


### Example:

```C
Panel.send(MonitorInput_1, true); // set non-volatile
Panel.send(MonitorLabel_1, "Frequency (Hz)"); // set label
Panel.send(MinMonitorInput_1, (int16_t)1); // set minimum value
Panel.send(MaxMonitorInput_1, (int16_t)10000); // set maximum value
Panel.send(MonitorInput_1, (int16_t)1000); // set initial value

PanelCallback(vp_channel event) {
  switch (vp_channel event) {
    case MonitorInput_1:
      if (Panel.vpr_type==vp_type::vp_void) Panel.send(Display_1, "Input cancelled");
      if (Panel.vpr_type==vp_type::vp_int) Panel.sendf(Display_1, "Frequency %d Hz", Panel.vpr_int);
      break;
    ...
  }
}
```

### See also:
[MonitorInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MonitorInput_'x'-Channel)<br>
[MonitorInputLabel_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MonitorInputLabel_'x'-Channel)<br>
[MinMonitorInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MinMonitorInput_'x'-Channel)<br>
[send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.send()-Function)<br>
[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback()-Function)<br>
[Monitor Panel Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Monitor-Panel-Controls)<br>