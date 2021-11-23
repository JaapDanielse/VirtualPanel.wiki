**UnixTime request and receives a Unix time code**<br>
When using "real time" in an application this channel provides the means to retrieve the current time from the panel.
This results in a uint32_t (long) event on the same channel which contains the local Unix time code from the PC where the panel is running.<br>
The uint32_t is compatible with the standard Arduino TimeLib library<br>

_Reserved to the [Application Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Application-Controls)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|void| Request Time. |

**Receive** 

|Type|Description|
|:---------|:-----------------------|
|uint32_t| (local) Unix time code. |
### Example:

```C
Panel.send(UnixTime); 

PanelCallback(vp_channel event) {  
  switch (event) {  
    case UnixTime: 
      setTime(Panel.vpr_ulong); // setTime is a TimeLib function 
      break;
    ...
  } 
} 
````

### See also:

[send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.send()-Function)<br>
[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback()-Function)<br>
[PanelSyncRequest()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelSyncRequest()-Function)<br>
[Application Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Application-Controls)<br>
[TimeLib](https://www.pjrc.com/teensy/td_libs_Time.html)<br>
[Basic Examples G](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#clock-g)<br>