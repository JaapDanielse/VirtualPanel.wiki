**Sets the maximum value or string length of the PanelInputs on the main panel**<br>
The panel has 2 Inputs each with their own channel (PanelInput_1 - PanelInput_2).<br>
The MaxPanelInput_1 and MaxPanelInput_2 set the maximum value or string length for PanelInput_1 and PanelInput_2<br>

![](https://user-images.githubusercontent.com/21175753/57162018-5313e400-6ded-11e9-82d9-61e0c334519f.png)

The input maintains the type sent to it and checks if the value is valid for its type and the specified Minimum and Maximum value.<br>
When a value is invalid the value it is displayed in red.<br>

_Reserved to the [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|number*| Sets input minimum value. |
|int16_t| For text input, sets input minimal string length. |

` * Any type capable of containing the desired maximum value`<br>


### Example:

```C
Panel.send(PanelInput_1, true); // set non-volatile
Panel.send(PanelInputLabel_1, "Frequency (Hz)"); // set label
Panel.send(MinPanelInput_1, (int16_t)1); // set minimum value
Panel.send(MaxPanelInput_1, (int16_t)10000); // set maximum value
Panel.send(PanelInput_1, (int16_t)1000); // set initial value

PanelCallback(vp_channel event) {
  switch (event) {
    case PanelInput_1:
      if (Panel.vpr_type==vp_type::vp_void) 
        Panel.send(Display_2, "Input cancelled");
      if (Panel.vpr_type==vp_type::vp_int) 
        Panel.sendf(Display_2, "Frequency %d Hz", Panel.vpr_int);
      break;
    ...
  }
}
```

### See also:
[PanelInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelInput_'x'-Channel)<br>
[PanelInputLabel_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelInputLabel_'x'-Channel)<br>
[MinPanelInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MinPanelInput_'x'-Channel)<br>
[send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.send()-Function)<br>
[Main Panel Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel-Controls)<br>
[Basic Examples F](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#input-f)<br>