The _Circle function allows you to pack a set of circle parameters into a string to enable sending a complete circle (segment) as one entity.

### Declaration

Circle (section) 
`char 8  _Circle(byte x, byte y, byte rad, int16_t angle, int16_t arc);`

Full circle overload
`char 8  _Circle(byte x, byte y, byte rad);`

The center of the circle is defined by x,y (both 0-255)
The radius (0-255) by rad.
The angle defines the starting point of the circle (0-360) starting at the top clockwise.
The arc defines the arc of the circle (0-360) to be drawn. (360 is a full circle).

![Circle](https://user-images.githubusercontent.com/21175753/94362577-9e065980-00bc-11eb-9f43-7fcc87beeaba.png)

### Example

```C
byte x = 128;
byte y = 110;
byte rad = 50;
int16_t angle = 90; 
int16_t arc = 180; 

Panel.send(GraphDrawCircle, _Circle(x, y, rad)); // Draw a full circle at 128,110 radius 50.
Panel.send(GraphDrawCircle, _Circle(x, y, rad, angle, arc)); // Draw the bottom half circle (smile) at 128,110 radius 50.
```

### See also
[GraphDrawCircle](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphDrawCircle-Channel)<br>
[_VCircle()](https://github.com/JaapDanielse/VirtualPanel/wiki/_VCircle()-Function)<br>
[Panel.send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.send()-Function)<br>