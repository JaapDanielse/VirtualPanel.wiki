The message panel simply displays all messages going over the usb connection in readable way.<br>
This can help solving problems where messages seem to disappear or come out of nothing :).<br>

![MessageLog](https://user-images.githubusercontent.com/21175753/106357524-d5a13e80-6306-11eb-8208-0750f79efd32.png)

Message log format

|Section|content |
|------|---------------------|
|Sequence number| Message Sequence number since start |
|Direction| S/R (R Incomming (to the panel) messages (Receive) / S Outgoing (from the panel messages (Send)) |
|Channel Name| Big font|
|Data Type| (vp_void, vp_bool, vp_string, vp_byte, vp_int, vp_uint, vp_long, vp_ulong, vp_float)|
|Data| value or string |


The message stream to the log can be put on hold and the log data can be saved to a file.<br>
When on hold incoming data will not be retained.<br>
