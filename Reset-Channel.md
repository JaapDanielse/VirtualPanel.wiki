**The Reset channel**<br>
sadadad<br>


_Reserved to the [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|void| Sounds 500 Hz during 400 ms. |
|int16_t| Sounds specified frequency during 400 ms. |
|ulong32_t| Sounds specified frequency during specified time. |

The Frequency of the beep ranges from 37 to 32767 hertz.<br>
The Duration is measurend in milliseconds.<br>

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