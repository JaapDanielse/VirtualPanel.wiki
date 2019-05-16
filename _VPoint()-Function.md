The _VPoint function allows you (similar to th_Point() function) to pack the X an Y values (byte) into a unsigned int (uint16_t) to enable sending a point coordinate as one entity.<br>
In this function however the Y value is mapped to a GraphValue coordinate (0-255 bottom to top of screen) rather than a pixel coordinate (0-220 bottom to top of screen).

### Declaration

`uint16_t _VPoint(byte x, byte y);`

### Example

```C
byte X=10;
byte Y=5;
Panel.Send(GraphPixel, _VPoint(X, Y); // Set a pixel on 10, 5
```

### See also
[GraphDrawLine](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphDrawLine-Channel)<br>
[GraphDrawPixel](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphDrawPixel-Channel)<br>
[GraphText](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphText-Channel)<br>
[Panel.Send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Send()-Function)<br>