The MonitorLog provides a scrolling text box on the monitor panel.
This allows to sen log data to this panel and save it as a file when required.<br>

**Monitor panel**<br>

_Reserved to the [Monitor Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Monitor-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|any| adds a line with data to the MonitorLog. |
|$CLEAR| clears MonitorLog data. |


### Example:

```C
Panel.sendf(MonitorLog, "Switched on after %d seconds", Seconds ); 
```
### See also:

[send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.send()-Function)<br>
[sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.sendf()-Function)<br>
[Monitor Panel Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Monitor-Panel-Controls)<br>
[Basic Examples D](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#monitor-and-info-d)<br>
