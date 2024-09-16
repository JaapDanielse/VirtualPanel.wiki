**Controls visibility, of MonitorInputs on the monitor panel**<br>
The panel has 6 Inputs each with their own channel (MonitorInput_1 - MonitorInput_6).<br>
These allow the input of numbers or text using the keyboard. Using additional channels the input label, minimum - and maximum values or string length can be set.<br>
The inputs each overlap their corresponding Field: MonitorInput_1 overlaps MonitorField_1<br>

![image](https://user-images.githubusercontent.com/21175753/57720772-d4d3ff00-7682-11e9-8c0e-7fc01831823c.png)<br>

An input can be activated as volatile (it disappears when a value is submitted or cancelled) or 
it can be activated as non-volatile it remains visible all the time.<br>
The input maintains the type sent to it and checks if the value is valid for its type.<br>
When a value is invalid the value it is displayed in red.<br>

_Reserved to the [Monitor Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Monitor-Panel)_

### Channel data:

**Send**
|Type|Description|
|:---------|:-----------------------|
|bool| `true` sets button non-volatile*, `false` hides input. |
|number**| Sets input initial value. |
|string| Sets input initial text. |

` * Volatile is default`<br>
` ** The sent type is maintained when submitted `<br>


**Receive** 
|Type|Description|
|:---------|:-----------------------|
|void| When input is cancelled. |
|number*| When Input is submitted. |
|string*| When Input is submitted. |

` * Same as input`<br>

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
[MonitorInputLabel_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MonitorInputLabel_'x'-Channel)<br>
[MinMonitorInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MinMonitorInput_'x'-Channel)<br>
[MaxMonitorInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MaxMonitorInput_'x'-Channel)<br>
[send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.send()-Function)<br>
[sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.sendf()-Function)<br>
[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback()-Function)<br>
[Panel Variables](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel-Variables)<br>
[Monitor Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Monitor-Panel)<br>
[Monitor Panel Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Monitor-Panel-Controls)<br>