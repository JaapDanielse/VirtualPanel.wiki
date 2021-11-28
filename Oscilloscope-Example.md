# (AVR) Oscilloscope Example / Showcase

_VirtualPanel\Examples\Q-AVR Showcases\Oscilloscope_<br>

![OscilloscopePanelView](https://user-images.githubusercontent.com/21175753/91706869-476e3400-eb7f-11ea-98f1-42d0f21dcab2.png)

[Oscilloscope_QuickReference.pdf](https://github.com/JaapDanielse/VirtualPanel/files/3220245/Oscilloscope_QuickReference.pdf)

This example is dependent on the AVR processor architecture as used on, for instance, the Uno, Nano and Mega.
It is primarily intended to show the VirtualPanel's possibilities.<br>

But, although (very) limited in its possibilities this sketch lets you experiment
with a real working oscilloscope built on just the Arduino hardware. Using a few resistors and a small capacitor
(_see schematics below_) enhances the possibilities.<br>
If you get the idea of an oscilloscope using this one, it may be time to buy a real one :).<br>

## Reference

### Trigger mode
auto:  display new trace regardless of trigger.<br>
normal: display trace only after a trigger.<br>
single event: sample until  first trigger, display and pause.<br>

### Trigger Rising/Falling
Rising: A trigger occurs on a rising voltage when the set trigger level is reached.<br>
Falling: A trigger occurs on a falling voltage when the set trigger level is reached.<br>

### Trigger Level
Set trigger Voltage level.<br>

### Run/Pause
Starts and pauses sampling.<br>
Pause is automatically invoked by single  event trigger mode.<br>

### Input Attenuation (V/div)
Selectable settings are 100, 200, 500 mV and 1* or 2 V/div.<br>
`*default`<br>

### Time Base (t/div)
Select the displayed time per division: 1, 2, 5, 10*, 20, 50, 100, 200 or 500 ms and 1, 2 or 5 s per division.<br>
`*default`<br>

### Position (x/y)
Position wave in frame vertical and set frame in time (shift)<br>

### Measure Volts (on screen)
When activated display Volts between set points using left- and right mouse click.<br>

### Measure time (on screen)
When activated display time between set points using left- and right mouse click.<br>
(can be used together with measure Volts)<br>

### Info
Show or hide info panel<br>

### Image
Saves graph screen as a .png<br>

## Documentation
This example/showcase oscilloscope application is built on the standard hardware functions of the AVR processor types used in the Arduino Uno, Nano and Mega.<br>
It samples at a maximum rate of 20K samples/sec. (50 μS / sample) And (without additional hardware) can measure 0 to 5 volts.<br>

### Input signal
Signal input must be connected to the A0 pin.<br>
Ground to GND.<br>

### Grid
The screen is divided into sections (6 horizontal / 5 vertical) by a grid. Grid sections are called divisions.<br>

### Time (t/div)
Time is displayed horizontally.<br>
The amount of time depends on the setting of time per division (grid section) <br>

![PanelOneGraphImage2](https://user-images.githubusercontent.com/21175753/57193750-ffb1ab00-6f3e-11e9-82a6-fdd41e54065d.png)<br>
_50 Hz at 20ms/div._<br>

![PanelOneGraphImage1](https://user-images.githubusercontent.com/21175753/57193759-10fab780-6f3f-11e9-8b15-c333bbc38376.png)<br>
_50 Hz at 10ms/div._<br>

Time per division can be set at:<br>
1, 2, 5, 10, 20, 50, 100, 200, 500, 1000, 2000, 5000 milliseconds per division. This influences the time per frame.<br>

### Attenuation (V/div)<br>
Volts are displayed vertically.<br>
The display size depends on the attenuator setting in mV or V/div. Attenuation can be set to 2 V/div, 1 V/div or 500, 200 and 100 mV/div. <br>

![PanelOneGraphImage3](https://user-images.githubusercontent.com/21175753/57193753-02ac9b80-6f3f-11e9-8cd7-a86324aef220.png)<br>
_Same wave but now 2.0 V/div instead of 1.0 V/div._<br>

In this showcase application the AVR AD converter uses the USB 5V supply voltage as reference. Therefore the input signal should lie between 0V and 5V. The voltage setting allows you to vertically shrink or enlarge the image to a convenient size.<br>



### Position (x/y)
With y position you can position the wave in the center of the screen.<br>
The X positions allows you to shift trough time. <br>
This only works in running mode.<br>

### Trigger

**Trigger Level**
The setting of this control selects the Voltage level at which a trigger is searched in the sampled data.<br>
When triggers occurs at exactly the same point on a recurring waveform, a steady image is displayed.<br>

**Trigger Edge Rising/Falling**
Rising: A trigger occurs on a rising voltage when the set trigger level is reached.<br>
Falling: A trigger occurs on a falling voltage when the set trigger level is reached.<br>

**Mode Auto:** trace is displayed even if no trigger is found.  
**Mode Normal:** trace is only displayed if a trigger point is found.<br>
**Mode Single event:** Waits for (first) trigger, displays and activates pause.<br>
This is used to view single events. (e.g.) voltage changes during switch on or switch off.<br>

![OscilloscopeSingleEvent](https://user-images.githubusercontent.com/21175753/57193793-8b2b3c00-6f3f-11e9-82ca-a1b2703b69dc.png)<br>
_Power supply switch on.<br>_
_Measurements (in blue) show it takes ±27 mS to stabilize.<br>_

### Measurements (Volt/Time)
(De)activate measurements.<br>
Use left- and right mouse click to set measurement points (See image above in blue).<br>

## Optional Hardware

### Input protection
The addition of a 10kOhm resistor in series with the input source provides an overvoltage protection for the input pin between -10V and +15V. Processor input clamping diodes should withstand 1mA – through 10k = 10V with reference to GND or +5V.<br>


### A simple input circuit
2 resistors (of 1MOhm each) bias the AD input pin to 2.5V (half the AD-converter reference voltage).<br>

![ScopeCircuitsBasicCircuits](https://user-images.githubusercontent.com/21175753/58384465-0b463e00-7fe2-11e9-97be-8f47cdcb58be.png)

In this case only AC voltages can be measured. To separate the AC signal from the incoming signal a 1 μF capacitor is connected as shown in the circuit diagram.<br>

![ADCAttenuator](https://user-images.githubusercontent.com/21175753/91708748-0cb9cb00-eb82-11ea-89df-f36ba3d4fb34.png)<br>
Rin = 1M // 1M = 500k<br>
|Attenuation| Rx |Max DC input|Max AC ampl|
|:------------:|:------------:|:------------:|:------------:|
|1x|short|+5V|2.5V|
|3x|1M|+15V|7.5V|
|5x|2M|+25V|12.5V|
|7x|3M|+35V|17.5V|
|9x|4M|+45V|22.5V|

If DC voltages are to be measured, the upper 1MΩ resistor has to be disconnected from the 5V supply and paralleled with
the 1MΩ resistor to ground (with a switch) (see diagram). 
In both AC and DC configurations the AD-input resistance is 500KΩ.<br>

In the software the values for the AC filter and the Attenuator multiplier must be set according to the chosen values.

```C
const int  AttenuatorMultiplier = 3; // hardware multiplier (1 = none) 
const int  ACFilter = 1; // hardware AC filter (0=none)
```
Values shown comply with an AC filter and 1 MΩ resistor which gives a 3x attenuation.


### Attenuator 1X / 10X
To measure even higher voltages a readily available oscilloscope probe with a 10x attenuator may be used.<br>
2 resistors (of 2MOhm each) bias the AD input pin to 2.5V (half the AD-converter reference voltage).<br>

![StandardProbe](https://user-images.githubusercontent.com/21175753/91708569-ccf2e380-eb81-11ea-9f08-04613005b7bf.png)

In both AC and DC configurations the AD-input resistance is 1 MΩ (which is standard to oscilloscopes).<br>

2IΔ 2019

