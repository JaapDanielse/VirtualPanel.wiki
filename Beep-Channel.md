**Sounds a tone of the specified frequency on the PC (if audio is enabled)**<br>
Uses the standard windows beep function to create tone.<br>
The channel can be activated by a void which generates a 500 Hz tone during 400 ms.<br>
Activated with a int16_t the frequency is determined by it's value where the duration is still 400 ms.<br>
When activated with a long32_t value which packs both frequency and duration both can be controlled.<br>
To make this accessible a _Sound(freq, dur) helper function is available.<br>

_Reserved to the [Application Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Application-Controls)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|void| Sounds 500 Hz during 400 ms. |
|int16_t| Sounds specified frequency* during 400 ms. |
|ulong32_t| Sounds specified frequency* during specified time**. |

` * The Frequency of the beep ranges from 37 to 32767 hertz.`<br>
`** The Duration is measured in milliseconds.`<br>

**Sound helper function:**<br>
ulong32_t _Sound(int freq, int dur)<br>

### Example:

```C
Panel.send(Beep);
Panel.send(Beep, 300);
Panel.send(Beep, _Sound(300, 500));
```

### See also:
[_Sound()](https://github.com/JaapDanielse/VirtualPanel/wiki/_Sound()-Function)<br>
[send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.send()-Function)<br>
[Application Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Application-Controls)<br>
[Basic Examples E](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#beep-e)<br>