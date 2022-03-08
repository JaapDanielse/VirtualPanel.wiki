The _Line function allows you to pack the X-from an Y-from and X-to Y-to  values (byte) into a unsigned long (uint32_t) to enable sending a line segment (two coordinates) as one entity.

### Declaration

`uint32_t _Line(byte XF, byte YF, byte XT, byte YT);`

### Example

```C
byte XFrom=10;
byte YFrom=10;
byte XTo=100;
byte YTo=100;
Panel.send(GraphDrawLine, _Line(XFrom, YFrom, XTo, YTo); // Draw a line from 10, 10 to 100, 100
```

### See also

[GraphDrawLine](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphDrawLine-Channel)<br>
[Panel.send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.send()-Function)<br>