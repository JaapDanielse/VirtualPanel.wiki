_VirtualPanel V1.1.0 - Under Construction_

**Controls visibility, of GraphInputs on the Graph panel**<br>
The panel has 5 Inputs each with their own channel (GraphInput_1 - GraphInput_5).<br>
These allow the input of numbers or text using the keyboard. Using additional channels the input label, minimum - and maximum values or string length can be set.<br>
The inputs each overlap their corresponding GraphLabel: GraphInput_1 overlaps GraphLabel_1<br>

![Clipboard01](https://user-images.githubusercontent.com/21175753/82738377-674bbb80-9d37-11ea-9a73-2b89b838a384.jpg)

An input can be activated as volatile (it disappears when a value is submitted or cancelled) or 
it can be activated as non-volatile it remains visible all the time.<br>
The input maintains the type sent to it and checks if the value is valid for its type.<br>
When a value is invalid the value it is displayed in red.<br>

_Reserved to the [Graph Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|bool| Sets button non-volatile (true) or volatile (false*). |
|number**| Sets input initial value. |
|string| Sets input initial text. |

`  * Default`<br>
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
  }
}
```

### See also:
[GraphInputLabel_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphInputLabel_'x'-Channel)<br>
[MinGraphInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MinGraphInput_'x'-Channel)<br>
[MaxGraphInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MaxGraphInput_'x'-Channel)<br>
[send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.send()-Function)<br>
[sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.sendf()-Function)<br>
[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback()-Function)<br>
[Panel Variables](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel-Variables)<br>
[Graph Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel)<br>
[Graph Panel Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel-Controls)<br>