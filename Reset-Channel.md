**The Reset channel resets the panel to the start condition**<br>
This can be used if more than one panel layout is used when switching layouts<br>
Resets the Main Panel, the Graph Panel and the Monitor Panel.

_Reserved to the [Application Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Application-Controls)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|void| Reset panel |

### Example:

```C
Panel.send(Reset);
```

### See also:

[send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.send()-Function)<br>
[Application Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Application-Controls)<br>
[Basic Examples S](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#multipanel-s)<br>