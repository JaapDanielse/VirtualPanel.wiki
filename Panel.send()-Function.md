The Panel.send() function alows you to send data to the Panel.
The function declaration is:<br>

`    Panel.send( int Channel-ID, variable);`

The Channel-ID is 

Variable indicates an overload of the function for each of the datatypes supported:<br>
_void, bool, byte, int16, uint16, int32, uint32, float, string_<br>

### Examples:

```C
      Panel.send(Display_1, true);
      Panel.send(Display_1, "$RED");
      Panel.send(Display_1, (byte)10);
      Panel.send(Display_1, (int16_t)10);
      Panel.send(Display_1, (uint16_t)65000);
      Panel.send(Display_1, "off");
```

### See also:
[Panel.sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.sendf()-Function)<br>
[Basic Examples A](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#button-a)<br>

