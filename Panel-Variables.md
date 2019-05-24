When receiving data from the panel application this is made available in one of the Panel variables.
The variable type is passed in the event call to the PanelCallback() function. 
The Variables themselves are publicly available from the panel they must be copied to a local variable
while handling the event. The value is not available after.<br>


|Variable name| Type |
|-----------------|---------|
|Panel.vpr_void |void|
|Panel.vpr_bool | bool|
|Panel.vpr_string | *char |
|Panel.vpr_int | int16_t|
|Panel.vpr_uint | unint16_t |
|Panel.vpr_long | int32_t |
|Panel.vpr_ulong | uint32_t
|Panel.vpr_float | float |

