When receiving data from the panel application this is made available in one of the Panel variables.
The variable type is passed in the event call to the PanelCallback() function. 
The Variables themselves are publicly available from the panel they must be copied to a local variable
while handling the event. The value is not available after.<br>


|Variable name| Type |Type Declaration|
|-----------------|---------|--------|
|Panel.vpr_void |void|vp-type::Void|
|Panel.vpr_bool | bool|vp-type::Boolean|
|Panel.vpr_string | *char |vp-type::String|
|Panel.vpr_byte | int16_t|vp-type::Byte|
|Panel.vpr_int | int16_t|vp-type::Int|
|Panel.vpr_uint | unint16_t |vp-type::Uint|
|Panel.vpr_long | int32_t |vp-type::Long|
|Panel.vpr_ulong | uint32_t|vp-type::Ulong|
|Panel.vpr_float | float |vp-type::Float|

When checking an incoming value The declaration is used:<br>
`if (type == vp-type::String) Send(Display_1, Panel.vpr_string);`


