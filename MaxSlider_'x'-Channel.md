**Sets maximum value of sliders on the main panel**<br>
The panel has 5 sliders with each their own channel (Slider_1 - Slider_5).
The maximum value of these sliders can be set using the MaxSlider_'x' channels (MaxSlider_1 -MaxSlider_5)<br>
The slider output is always between 0 and the set maximum.<br>
When the Slider maximum is set it's value is reset to 0. And its large change to 1/10th of the maximum value.<br>

_Reserved to the [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|int16_t| Sets slider maximum value. |


### Example:

```C
Panel.Send(Slider_1, "on\noff");
Panel.Send(MaxSlider_1, 255);

PanelCallback(event, type) { 
  switch (event) { 
    case Slider_1: 
      Panel.Sendf(Display_1, "Slider 1 value: %d", Panel.vpr_int); 
      break; 
    } 
  } 
```

### See also:
[Slider_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/Slider_'x'-Channel)<br>
[Send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Send())<br>
[Sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Sendf())<br>
[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback())<br>
[Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)<br>