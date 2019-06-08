The Panel.Send() function alows you to send data to the Panel.
The function declaration is:<br>

`    Panel.Send( int Channel-ID, variable);`

The Channel-ID is 

Variable indicates an overload of the function for each of the datatypes supported:<br>
_void, bool, byte, int16, uint16, int32, uint32, float, string_<br>

### Examples:

```C
      Panel.Send(Display_1, true);
      Panel.Send(Display_1, "$RED");
      Panel.Send(Display_1, (byte)10);
      Panel.Send(Display_1, (int16_t)10);
      Panel.Send(Display_1, (uint16_t)65000);
      Panel.Send(Display_1, "off");
```

### See also:
  * [Panel.Send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Send()-Function)
  * [Panel.Sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Sendf()-Function)


