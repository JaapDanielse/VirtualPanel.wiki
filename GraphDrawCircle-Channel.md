_VirtualPanel V1.1.0 - Under Construction_

**With GraphDrawCircle you can draw a circle or circle segment on the graph pane.**<br>
To write a circle a number of parameters are needed: the center coordinate (x,y), and the radius. 
Using the _Circle() helper function you can pack these parameters in one sting and draw the desired circle.
To write a circle section we also need a starting angle and an arc to describe where to start the circle segment and where to stop drawing. An overload ot the _Circle() functions allows these extra parameter.
For a complete description see: [_Circle()](https://github.com/JaapDanielse/VirtualPanel/wiki/_Circle()-Function)<br>

Since there is a difference between value level and point coordinate values range from 0 to 255 vertically and 0 to ValueCount horizontally. Coordinates are 0-220 vertically and 0-255 horizontally.
A additional function _VCircle() maps the Y values to GraphValue values to match the vertical difference is in aspect ratio. See: [_VCircle()](https://github.com/JaapDanielse/VirtualPanel/wiki/_VCircle()-Function)<br>

_Reserved to the [Graph Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|[_Circle()](https://github.com/JaapDanielse/VirtualPanel/wiki/_Circle()-Function)| Circle parameters: x,y radius, start-angle, arc |
|[_Circle()](https://github.com/JaapDanielse/VirtualPanel/wiki/_Circle()-Function)| Full circle parameters: x,y radius |
|[Color](https://github.com/JaapDanielse/VirtualPanel/wiki/Color)| Changes pixel color. |
|[Pen Size](https://github.com/JaapDanielse/VirtualPanel/wiki/Pen-size)| Changes pixel size. |


### Example:

### Example

```C
byte x = 128;
byte y = 110;
byte rad = 50;
int16_t angle = 90; 
int16_t arc = 180; 

Panel.send(GraphCircle, _Circle(x, y, rad)); // Draw a full circle at 128,110 radius 50.
Panel.send(GraphCircle, _Circle(x, y, rad, angle, arc)); // Draw the bottom half circle (smile) at 128,110 radius 50.
```

### See also:

[_Circle()](https://github.com/JaapDanielse/VirtualPanel/wiki/_Circle()-Function)<br>
[_VCircle()](https://github.com/JaapDanielse/VirtualPanel/wiki/_VCircle()-Function)<br>
[Color](https://github.com/JaapDanielse/VirtualPanel/wiki/Color)<br>
[Graph Panel Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel-Controls)<br>
