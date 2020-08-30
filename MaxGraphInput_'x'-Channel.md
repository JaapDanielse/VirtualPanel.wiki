_VirtualPanel V1.1.0 - Under Construction_

**Sets the maximum value or string length of the GraphInputs on the Graph panel**<br>
The panel has 6 Inputs each with their own channel (GraphInput_1 .. GraphInput_5).<br>
The MaxGraphInput_'x' sets the maximum value or string length for their corresponding GraphInput_'x'.<br>

The input maintains the variable type sent to it and checks if the value is valid for its type and the specified Minimum and Maximum value.<br>
When a value is invalid the value it is displayed in red.<br>

![Clipboard01](https://user-images.githubusercontent.com/21175753/82738377-674bbb80-9d37-11ea-9a73-2b89b838a384.jpg)

_Reserved to the [Graph Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|number*| Sets input minimum value. |
|int16_t| For text input, sets input minimal string lenth. |

` * Any type capable of containing the desired minimum value`<br>


### Example:

```C
Panel.send(GraphInput_1, true); // set non-volatile
Panel.send(GraphLabel_1, "Frequency (Hz)"); // set label
Panel.send(MinGraphInput_1, (int16_t)1); // set minimum value
Panel.send(MaxGraphInput_1, (int16_t)10000); // set maximum value
Panel.send(GraphInput_1, (int16_t)1000); // set initial value

PanelCallback(vp_channel event) {
  switch (vp_channel event) {
    case GraphInput_1:
      if (Panel.vpr_type==vp_type::vp_void) Panel.send(Display_1, "Input cancelled");
      if (Panel.vpr_type==vp_type::vp_int) Panel.sendf(Display_1, "Frequency %d Hz", Panel.vpr_int);
      break;
    ...
  }
}
```

### See also:
[GraphInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphInput_'x'-Channel)<br>
[GraphInputLabel_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphInputLabel_'x'-Channel)<br>
[MinGraphInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MinGraphInput_'x'-Channel)<br>
[send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.send()-Function)<br>
[sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.sendf()-Function)<br>
[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback()-Function)<br>
[Panel Variables](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel-Variables)<br>
[Graph Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel)<br>
[Graph Panel Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel-Controls)<br>