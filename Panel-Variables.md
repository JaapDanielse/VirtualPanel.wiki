When receiving data from the panel application this is made available in one of the Panel variables.
The Variables are publicly available from the panel. They must be copied to a local variable
while handling the event. The value is not available after.<br>
` myValue = Panel.vpr_int;`<br>

The variable type is made available in the Panel.vpr_type variable (of vp_type::).
In most cases there is no need to check the type of an incoming value since there can only be one.<br>

An exception are the input fields [PanelInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelInput_'x'-Channel) and [MonitorInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MonitorInput_'x'-Channel).
Here you either receive the type you sent to the input field or a void if the input was discarded.<br>

Example:<br>
`if (Panel.vpr_type == vp_type::vp_string) Send(Display_1, Panel.vpr_string);`

The Variables themselves are publicly available from the panel. They must be copied to a local variable
while handling the event. The value is not available after.<br>

|Variable name| Type |Type Name|
|:------------|:-------|:--------|
|Panel.vpr_void |void|vp_type::vp_void|
|Panel.vpr_bool |bool|vp_type::vp_boolean|
|Panel.vpr_string |char*|vp_type::vp_string|
|Panel.vpr_byte |int16_t|vp_type::vp_byte|
|Panel.vpr_int |int16_t|vp-type::vp_int|
|Panel.vpr_uint |unint16_t|vp_type::vp_uint|
|Panel.vpr_long |int32_t|vp_type::vp_long|
|Panel.vpr_ulong |uint32_t|vp_type::vp_ulong|
|Panel.vpr_float |float|vp_type::vp_float|

In Panel.vpr_type you can find the type oft the variable received. As shown in the example you can check the type before handling.

|Variable name| Holds|
|:------------|:-------|
|Panel.vpr_type |vp_type (of received value)|

### PanelSyncRequest function
For the PanelSyncRequest() function the built-in varable PanelSrqStatus contains the status after the call

|ResultCode|Return|Description|
|:---------|:-----|:-----------------------|
|vpsrq_Success|true| Successful operation|
|vpsrq_Timeout|false|Timeout occured|
|vpsrq_InvalidChannel|false|Channel other then ReadLineFile_x or UnixTime used |
|vpsrq_ConcurrencyErr|false|Concurrent use not supported |








