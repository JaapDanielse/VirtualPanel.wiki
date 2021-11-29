### Panel Overview
Overview of the graph panel controls. Channel names in blue.

![GraphPanel-i](https://user-images.githubusercontent.com/21175753/57582174-bffc3d80-74c1-11e9-8c91-42ed958e73b2.png)

### Graph (panel)
Panel itself can be set visible and invisible from the sketch.<br>
Reserved Channel: [Graph](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Channel)
<br>

### Grid
On the graph pane a grid can be activated to give visual aid to displayed graph values.
The graph is defined in the number of vertical divisions. The horizontal divisions are calculated 
to be as close to square as possible. In practice this means the vertical count times 1.2 gives the horizontal count.
e.g.5 vertical means 6 horizontal.<br>
Reserved Channel: [GraphGrid](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphGrid-Channel)
<br>

### Graph values
The graph panel supports 5 simultaneous graphs and two _types_ of graph: Static, displayed when all values are transferred and rolling: which moves from left to right as values come in. All values are bytes (0-255). The number of values from left to right can be set.
Sending a color string as value will set the graph color.
Reserved Channel: 
[GraphValue_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphValue_'x'-Channel),
[GraphValueCount_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphValueCount_'x'-Channel)
<br>

### Captions
To give easy access to text in the graph there are two fixed text positions: top left and bottom left of the graph pane.
Next to this text can be placed through GraphText. 
Reserved Channel: 
[GraphCaption_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphCaption_'x'-Channel)
<br>

### Labels
Labels are display sections that can be selected on the graph panel. The labels can be associated to a graph by setting a color bar in the front.<br>
Reserved Channel: 
[Graph_Label_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph_Label_'x'-Channel)
<br>

### Buttons
Similar to the buttons in the main panel.<br>
Reserved Channel: 
[GraphButton_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphButton_'x'-Channel)
<br>

### Drawing (point, Line, Circle, Text)
Next to the graph functions there are drawing functions. This include writing a line section, writing consecutive line points, a single pixel, a circle and a text on a specific place on the pane.<br>
A set of helper functions aid in packing point or line coordinates in one data structure.<br>
Reserved Channels: 
[GraphDrawPixel](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphDrawPixel-Channel),
[GraphDrawLine](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphDrawLine-Channel),
[GraphDrawCircle](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphDrawCircle-Channel),
[GraphText](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphText-Channel),
<br>

### Click
Reserved Channels:
Clicking the mouse in the graph pane generates events in the sketch that can be used to draw or measure (see: oscilloscope and Logic analyzer examples).<br>
[GraphClick](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphClick-Channel),
[GraphRightClick](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphClick-Channel),
[GraphDoubleClick](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphClick-Channel)

### See also:
[Basic Examples H](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#rolling-graph-h) (_roling graph_)<br>
[Basic Examples I](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#static-graph-i) (_static graph_)<br>
[Basic Examples J](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#draw-j) (_draw_)<br>
[Basic Examples K](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#point-click-k) (_point click_)<br>
