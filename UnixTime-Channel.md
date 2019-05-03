**UnixTime request and receives a Unix time code**<br>
When using "real time" in an application this channel provides the means to retrieve the current time from the panel.<br>
This results in a uint32_t (long) event on the same channel which contains the local unix time code from the PC where the panel is running.<br>
The uint32_t is compatible with the standard Arduino TimeLib library<br>

_Reserved to the [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

||Type|Description|
|:---------|:-----------------------|
|void| Request Time. |

**Receive** 

|Type|Description|
|:---------|:-----------------------|
|uint32_t| (local) Unix time code. |
### Example:

`Panel.Send(UnixTime); `<br>
<br>
`PanelCallback(event, type) {  `<br>
&nbsp;`switch (event) { //`<br>
&nbsp;&nbsp;`case UnixTime:`<br>
&nbsp;&nbsp;&nbsp;`setTime(Panel.vpr_ulong); // setTime is a TimeLib function`<br>
&nbsp;&nbsp;&nbsp;`break;`<br>
&nbsp;&nbsp;  `}`<br>
&nbsp;`}`<br>


### See also:

[Send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Send())<br>
[Sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Sendf())<br>
[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback())<br>
[Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)<br>