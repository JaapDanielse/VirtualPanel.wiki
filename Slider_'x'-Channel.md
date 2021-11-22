**Controls visibility, text and color of sliders on the main panel**<br>
The panel has 5 sliders with each their own channel (Slider_1 - Slider_5).
When changed a slider generates a (int16_t) slider channel event carrying the value of the slider in the
Panel.vpr_int Panel variable.<br>
The maximum value of a channel can be set using the MaxSlider_'x' channels (MaxSlider_1 -MaxSlider_5)<br>
The (initial) value of a slider can be set by sending an int16_t value to it's chanel.<br>
Sliders overlay with buttons. A set of three buttons can be replaced by a Slider.

_Reserved to the [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|bool| Sets slider visible. |
|string| Sets visible and changes slider label text. |
|int16_t| Sets slider initial value. |

**Receive** 

|Type|Description|
|:---------|:-----------------------|
|int16_t| When slider is moved. |


### Example:

```C
Panel.send(Slider_1, "on\noff");

PanelCallback(vp_channel event) {  
  switch (event) { 
    case Slider_1:
      Panel.sendf(Display_1, "Slider 1 value: %d", Panel.vpr_int);
      break;
    ...
  }
}
```

### See also:

[send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.send()-Function)<br>
[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback()-Function)<br>
[Panel Variables](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel-Variables)<br>
[Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)<br>
[MaxSlider_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MaxSlider_'x'-Channel)<br>
[Basic Examples B](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#slider-b)<br>
