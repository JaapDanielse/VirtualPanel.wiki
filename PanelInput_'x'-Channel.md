**Controls visibility, of PanelInputs on the main panel**<br>
The panel has 2 Inputs each with their own channel (PanelInput_1 - PanelInput_2).<br>
These allow input of numbers or text. Using additional channels the input label, minimum - and maximum values or string length can be set.<br>
The inputs each overlap two Main Panel Displays: <br>
Input_1:  Display_1 and Display_3<br> 
Input_2:  Display_2 and Display_4<br>

![](https://user-images.githubusercontent.com/21175753/57162018-5313e400-6ded-11e9-82d9-61e0c334519f.png)

An input can be activated as volatile (it disappears when a value is submitted or cancelled) or 
it can be activated as non-volatile it remains visible all the time.<br>
The input maintains the type sent to it and checks if the value is valid for its type.<br>
When a value is invalid the value it is displayed in red.<br>

_Reserved to the [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|bool| `true` sets button non-volatile*, `false` hides input. |
|number**| Sets input initial value. |
|string| Sets input initial text. |

`  * Volatile is default`<br>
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
[PanelInputLabel_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelInputLabel_'x'-Channel)<br>
[MinPanelInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MinPanelInput_'x'-Channel)<br>
[MaxPanelInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MaxPanelInput_'x'-Channel)<br>
[send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.send()-Function)<br>
[sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.sendf()-Function)<br>
[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback()-Function)<br>
[Panel Variables](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel-Variables)<br>
[Main Panel Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel-Controls)<br>
[Basic Examples F](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#input-f)<br>