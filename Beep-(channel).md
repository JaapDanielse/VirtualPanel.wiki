**Souds a Beep of the specified frequnecy on the PC (if audio is enabled)**<br>
Uses the standard windows beep function to create tone.<br>
The channel can be activated by a void which generates a 500 Hz tone during 400 ms.<br>
Activated with a int16_t the frequency is determined by it's value wher the duration is still 400 ms.<br>
When activated with a long32_t value which packs both frequency and duration both can be controlled.<br>
To make this accessible a _Sound(freq,dur) helper funtion is avaqilable.<br>

_The Beep__'x' _channels are reserved to the [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|void| Sounds 500 Hz during 400 ms. |
|int16_t| Sounds specified frequency during 400 ms. |
|ulong32_t| Sounds specified frequency during specified time. |

**Sound helperfunction:**<br>
ulong32_t _Sound(int freq, int dur)<br>

### Example:

`Panel.Send(Beep); `<br>
`Panel.Send(Beep, 300); `<br>
`Panel.Send(Beep, _Sound(300, 500)); `<br>

### See also:

[Send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Send())<br>
[Sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Sendf())<br>
[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback())<br>
[Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)<br>
[MaxSlider_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MaxSlider_'x'-(channel))