**UnixTime request and receives a Unix time code**<br>
When using "real time" in an application this channel provides the means to retrieve the current time from the panel.
This results in a uint32_t (long) event on the same channel which contains the local Unix time code from the PC where the panel is running.<br>
The uint32_t is compatible with the standard Arduino TimeLib library<br>

_Reserved to the [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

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
Panel.Send(UnixTime); 

PanelCallback(event, type) {  
  switch (event) {  
    case UnixTime: 
      setTime(Panel.vpr_ulong); // setTime is a TimeLib function 
      break; 
  } 
} 
````

### See also:

[Send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Send()-Function)<br>
[Sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Sendf()-Function)<br>
[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback()-Function)<br>
[Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)<br>