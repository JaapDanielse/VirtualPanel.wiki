**The Reset channel resets the panel to the start condition**<br>
This can be used if more than one panel layout is used when switching layouts<br>
Resets the Main Panel, the Graph Panel and the Monitor Panel.

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|void| Reset panel |

### Example:

```C
Panel.Send(Reset);
```

### See also:

[Send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Send()-Function)<br>
[Sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Sendf()-Function)<br>
[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback()-Function)<br>
[Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)<br>