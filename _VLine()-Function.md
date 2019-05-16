The _Line function allows you  (similar to the _VLine() function)  to pack the X-from an Y-from and X-to Y-to  values (byte) into a unsigned long (uint32_t) to enable sending a line segment (two coordinates) as one entity.
In this function however the Y values are mapped to a GraphValue coordinate (0-255 bottom to top of screen) rather than a pixel coordinate (0-220 bottom to top of screen).

### Declaration

`uint32_t _VLine(byte XF, byte YF, byte XT, byte YT);`

### Example

```C
byte XFrom=10;
byte YFrom=10;
byte XTo=100;
byte YTo=100;
Panel.Send(GraphLine, _VLine(XFrom, YFrom, XTo, YTo); // Draw a line from 10, 10 to 100, 100
```

### See also

[GraphDrawLine](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphDrawLine-Channel)<br>
[Panel.Send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Send()-Function)<br>