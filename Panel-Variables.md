When receiving data from the panel application this is made available in one of the Panel variables.
The Variables are publicly available from the panel they must be copied to a local variable
while handling the event. The value is not available after.<br>
` myValue = Panel.vpr_int;`<br>

The variable type is made available in the Panel.vpr_type variable (of vp_type::).
In most cases there is no need to check the type of an incoming value since there can only be one.
An exception are the inputs where you either receive the type sent to the input or a void if discarded.
See: [PanelInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelInput_'x'-Channel)<br>
Example:<br>
`if (Panel.vpr_type == vp-type::String) Send(Display_1, Panel.vpr_string);`

The Variables themselves are publicly available from the panel they must be copied to a local variable
while handling the event. The value is not available after.<br>

|Variable name| Type |Type Declaration|
|-----------------|---------|--------|
|Panel.vpr_void |void|vp_type::vp_void|
|Panel.vpr_bool | bool|vp_type::vp_boolean|
|Panel.vpr_string | *char |vp_type::vp_string|
|Panel.vpr_byte | int16_t|vp_type::vp_byte|
|Panel.vpr_int | int16_t|vp-type::vp_int|
|Panel.vpr_uint | unint16_t |vp_type::vp_uint|
|Panel.vpr_long | int32_t |vp_type::vp_long|
|Panel.vpr_ulong | uint32_t|vp_type::vp_ulong|
|Panel.vpr_float | float |vp_type::vp_float|




