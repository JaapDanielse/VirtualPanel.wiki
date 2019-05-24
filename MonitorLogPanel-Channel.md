The MonitorLogPanel provides a scrolling text box on the monitor panel.
This allows to sen log data to this panel and save it as a file when required.<br>

**Monitor panel**<br>

_Reserved to the [Monitor Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Monitor-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|any| adds a line with data to the monitor. |


### Example:

```C
Panel.Sendf(MonitorLogPanel, "Switched on after %d seconds", Seconds ); 
```
### See also:

[Send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Send()-Function)<br>
[Sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Sendf()-Function)<br>
[Monitor Panel Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Monitor-Panel-Controls)<br>
