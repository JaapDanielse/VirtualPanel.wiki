The _Point function allows you to pack an X (byte) and a Y (byte) into a unsigned int (uint16_t) to enable sending a point coordinate as one entity.

### Declaration

`uint32_t _Point(byte x, byte y);`

### Example

```C
byte X=10, Y=5;
Panel.Send(GraphPixel, _Point( X, Y); // 
```

### See also

[Beep](https://github.com/JaapDanielse/VirtualPanel/wiki/Beep-Channel)<br>
[Panel.Send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Send()-Function)<br>