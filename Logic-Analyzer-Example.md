# (AVR) Logic Analyzer Example/Showcase

_VirtualPanel\Examples\Q-AVR Showcases\LogicAnalyzer_<br>

![LogicAnalyzerQuickref](https://user-images.githubusercontent.com/21175753/59147709-2449e880-89ff-11e9-8468-3bd6021d6f91.png)

[LogicAnalyzer_QuickReference.pdf](https://github.com/JaapDanielse/VirtualPanel/files/3268568/LogicAnalyzer_QuickReference.pdf)

This example is dependent on the AVR processor architecture as used on, for instance, the Uno, Nano and Mega.
It is primarily intended to show the VirtualPanel's possibilities.

But, although (very) limited in its possibilities (only 4 channels and relatively slow) this sketch (in combination with VirtualPanel) lets you experiment with a real working Logic Analyzer  built on just the Arduino hardware.<br>
If you get the idea of a Logic Analyzer using this one, it may be time to buy a real one :).<br>

## Reference

### Capture
Starts data capture.<br>
Led is on while capture or trigger takes place.<br>

### Trigger (on/off)
Selects trigger on or off.<br>
When “on” trigger channel and and trigger edge (rising/falling) are activated.<br>

### Trigger channel
One of the four channels (0-3) can be selected as trigger source. The channel number on button an led color are changed to indicate channel.<br>

### Trigger Rising/Falling
Rising: waits for a rising edge in the selected channel .<br>
Falling: waits for a falling edge on the selected channel.<br>
N.B. Any button will interrupt trigger wait an return without capturing new data.<br>

### Speed (per Sample)
Selects time in micro Seconds per sample. Time per division is derived from this.<br>

|Time per sample|Time per division|
|---------------|-----------------|
|      2 μs/Sa|	  20 μs/div|
|      5 μs/Sa|	  50 μs/div|
|    10 μs/Sa|	100 μs/div|
|    20 μs/Sa|	200 μs/div|
|    50 μs/Sa|	500 μs/div|
|  100 μs/Sa*|	    1 ms/div|
|  200 μs/Sa|	    2 ms/div|
|  500 μs/Sa|	    5 ms/div|
|      1 ms/Sa|	  10 ms/div|
|      2 ms/Sa|	  20 ms/div|
|      5 ms/Sa|	  50 ms/div|
|    10 ms/Sa|	100 ms/div|

`* default`<br>

### Image
Saves graph screen as a .png


### Buffer (size)
Selects the number of samples<br>
100, 200, 500, 1000, 2000* <br>
`* default`<br>
Speed, time per div. and buffer size shown in display<br>

### Position
Allows to scroll through the buffer. The time division indicators (in the top of the graph panel) change accordingly. <br>
The leading edge position is shown in the display.<br>

### Measure
(De)activate measurements.<br>
Use left- (X1) and right (X2) mouse click to set measure-ment points. Points can be position throughout the buffer.<br>

### Info
Opens/closes info screen.<br>

## FourBit-Sample Generator
To have a source of signals to experiment with I built a simple Sample Generator.
It generates a choice of different signals and allows to change the delays between changes
in effect setting the frequency.

![SampleGenerator](https://user-images.githubusercontent.com/21175753/59147720-46dc0180-89ff-11e9-8f49-f22f8c823fa0.png)

The Sketch for this generator is in a separate folder in the LogicAnalyzer folder.
