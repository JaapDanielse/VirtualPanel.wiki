The _Point function allows you to pack the X an Y values (byte) into a unsigned int (uint16_t) to enable sending a point coordinate as one entity.

### Declaration

`uint32_t _Point(byte x, byte y);`

### Example

```C
byte X=10;
byte Y=5;
Panel.Send(GraphPixel, _Point(X, Y); // Set a pixel on 10, 5
```

### See also

[Beep](https://github.com/JaapDanielse/VirtualPanel/wiki/Beep-Channel)<br>
[Panel.Send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Send()-Function)<br>