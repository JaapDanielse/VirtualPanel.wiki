The _Point function allows you to pack the X an Y values (byte) into a unsigned int (uint16_t) to enable sending a point coordinate as one entity.

### Declaration

`uint16_t _Point(byte x, byte y);`

### Example

```C
byte X=10;
byte Y=5;
Panel.Send(GraphPixel, _Point(X, Y); // Set a pixel on 10, 5
```

### See also
[GraphDrawLine](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphDrawLine-Channel)<br>
[GraphDrawPixel](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphDrawPixel-Channel)<br>
[GraphText](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphText-Channel)<br>
[Panel.Send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Send()-Function)<br>