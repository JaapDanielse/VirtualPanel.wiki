# (AVR) 4 Channel Voltmeter/Logger Example/Showcase

_VirtualPanel\Examples\Q-AVR Showcases\FourChannelVoltmeter_<br>

![MeterView](https://user-images.githubusercontent.com/21175753/91705570-6ff52e80-eb7d-11ea-91cf-026c63966669.png)

[4ChannelVoltmeter_QuickReference.pdf](https://github.com/JaapDanielse/VirtualPanel/files/4842858/4ChannelVoltmeter_QuickReference.pdf)

This example is dependent on the AVR processor architecture as used on, for instance, the Uno, Nano and Mega. It is primarily intended to show the VirtualPanel's possibilities.

Although limited in its possibilities, this sketch provides you with a usable (and useful) instrument.
This showcase demonstrates advanced functionality that can be achieved using both old and new (V1.1) functions in VirtualPanel.
The application demonstrates the use of multiple screen layouts (Meter, Settings, Log view), context dependent info screens, reading and writing data specific sections (recording settings, alarm index, log data) and indexing the recorded alarm positions in the log.

### Features
A number of AVR architecture specific functions are used. To enable accurate measurements a bandgap calibration is implemented. Oversampling measurements are used to gain 2 extra bits - 12 bit (4096) values.
Application settings are saved in the EEPROM memory and restored on restart.

### Limitations
Working (in principal) on just the Arduino hardware you can only measure positive between 0V and approx. 5V.
All measurements use the same ground, and this is also the USB ground. If this is a problem, because the ground of the circuit that is to be measured has a different potential, you can avoid this by using a USB isolation module (about $10), which causes the entire unit to float.
The voltage scale can be extended using voltage dividers (just a couple of resistors, _see:Attenuation_) but the common ground remains. 

## Log View
![LogView](https://user-images.githubusercontent.com/21175753/91705726-a763db00-eb7d-11ea-8fda-0b3c57f3e786.png)

In log view mode you can view a previously made recording. 
You simply open a recorded log file and then play or page through it.
You can also search for the next or previous alarm condition.

## Settings
![Settings](https://user-images.githubusercontent.com/21175753/91707578-50133a00-eb80-11ea-91e4-99c7dbfa0b02.png)

### Band Gap Calibration
In this Application the USB voltage is used as the reference voltage for the measurement of the Analog inputs.  
It measures its input values with this voltage as reference and is expressed in a 10 bit value. 
The smallest value that can be measured is the (USB) reference voltage divided by 1024. 
The input voltage is expressed in a number between 0 and 1023. 
The USB standard allows for voltages between 4.40V and 5.25V which makes quite a difference when measuring.
Now the Arduino processor has a feature called the Bandgap reference. This is based on the valence and conduction voltage levels of Silicon
and measures about 1.1 V. The "about" is depending on the specific implementation in your processor. It can vary quite a bit from processor to processor
but within the same processor it is fairly stable (there is a dependency on temperature and voltage but...). 
Once you know its voltage the program uses it to calculate the USB Voltage.
To measure this the Application asks you to measure the voltage between ground and the AREF pin. 

![Calibrate](https://user-images.githubusercontent.com/21175753/85883267-ff2e4080-b7e0-11ea-94ce-e769d215535c.jpg)

This pin is a stabilized connection to the Arduino VCC.
The value you enter is used to calulate the actual Bandgap reference voltage. This is stored in the EEPROM and when you re-connect to a random USB port after calibration it is used to determine the ports voltage. 
Measurements are made using the calibrated value and are (fairly) accurate up to about a 0,01V.

### Measurement Interval
The application measures all channels constantly. These measurements are displayed and recorded only on set intervals (default 250ms)
The interval can be set from 100ms to 2000ms.

![Interval](https://user-images.githubusercontent.com/21175753/85875598-c38d7980-b7d4-11ea-9a72-115ab1ad8130.jpg)

If an alarm occurs within the interval the highest/lowest value is maintained and displayed or recorded.

### Attenuation
If desired the range of the measurements can be extended by using a voltage divider. Using a few resistors the range can be extended up to 4 times
(approx. 20V). This can be done separately for each channel. 

![attenuation](https://user-images.githubusercontent.com/21175753/85883403-34d32980-b7e1-11ea-9414-f766fd944445.jpg)

See schematic below.

![MeterSchematics](https://user-images.githubusercontent.com/21175753/91707704-82249c00-eb80-11ea-80eb-2cf27634d13d.png)

R1 and R2 connect the input to ground. These should have relatively high values (100kOhm or more).
If they have (exactly) the same value the voltage is divided by two. (Attenuation 2x, and the range is extended to 2x the USB voltage = approx 10V.)<br>
If measurements are done without a voltage divider (range 0V to 5V), it is recommendable to insert a resistor of ca.10 kOhm (R3) between the voltage source and the input pin (of each channel). This is for the protection of the inputs, in case of an over or under voltage occurs.<br>
When a 2 resistor voltage divider is used, the upper resistor has the same protective effect on the input and the 10 kOhm is no longer necessary.

### Alarms
For each channel you can set alarm voltages that go off when measurements go above the upper threshold or below the lower threshhold.

![UpperAlarm](https://user-images.githubusercontent.com/21175753/85886711-dc068f80-b7e6-11ea-9a8c-7353a5c9d2d0.jpg)

![LowerAlarm](https://user-images.githubusercontent.com/21175753/85884315-bbd4d180-b7e2-11ea-9f59-9bd3e3a28476.jpg)

### Digits
You can set the number of decimal places used in display and recording. The default is set to two which is about the same as the practical accuracy is.

![Digits](https://user-images.githubusercontent.com/21175753/85892661-9f8c6100-b7f1-11ea-98eb-72f766f7167c.jpg)

If you want to enhance accuracy _See: Linear Correction Function_

## Voltmeter
The voltmeter supports 4 channels (A0 - A3) Measured values can be recorded. 
During recording Channels cannot be enabled or disabled and settings cannot be changed. 
In the image on the top of this page controls are described.
From the meter panel the settings panel and the logview panel can be activated.
Each panel has its own info panel. Both the info panel and the graph panel can be toggled on and off.

### Channel Names
In the graph Panel the graph labels show the channel names (default CH1 - CH4) these can be changed by double clicking the label.
The channels names are also displayed in the graph panel and stored as settings and as part of the recording.

### Alarms
If a measured value exceeds either the upper alarm value or lower alarm value the value is displayed as red (high) or blue (low).
If the threshold values are exceeded during a display interval the highest or lowest value is retained.

### Alarm Lines
When alarms are set an extra button appears on the left of the graph panel. This allows to display or hide alarm lines in the graph panel.
Alarm lines represent only set alarms. If an alarm is set to 0 it will not be shown. An alarm line starts with a channel color section to indicate the channel it belongs to. 

## Linear Correction Function
In the application is a linear correction function implemented that brings the displayed values closer to reality (at least my DMM's reality).
I found that a series of Arduino's I tested could use the same correction parameters. This may not always be the case.
So here is how to fine-calibrate.

This requires a bit of coding and careful measurements and calculations.
In the main module code you find:
```C
const float SlopeCorrection  = 0.998336;  // linear correction function a (y=ax+b) where x = v-measured and y=displayed
const float OffsetCorrection = 0.012479;  // linear correction function b

//const float SlopeCorrection  = 1.0;  // use these lines when re-calibrating slope
//const float OffsetCorrection = 0.0;  // 
```
Change this to use the commented-out values (1.0 and 0.0).<br>
Now connect a voltage source of about 1.0V - 1.5V to an un-attenuated channel and measure with both a DMM and the application.<br>
Write down the values as _**x1**_ _(Display)_ and _**y1**_ _(DMM)_.<br>
Do the same with a voltage of between 3.5 and 4.5 volts. Write down the values as _**x2**_ _(Display)_ and _**y2**_ _(DMM)_.<br>
Now we will construct a linear function _**y = ax + b**_ that transforms input (x) into display value (y).

To find SlopeCorrection **a** - calculate _**(y2 - y1) / (x2 - x1) = a**_ _(should be close to 1)_

To find OffsetCorrection **b** - calculate _**y2 - (x2 * a) = b**_ _(should be close to 0)_

Now fill the found values for SlopeCorrection (_**a**_) and OffsetCorrection (_**b**_) into the code as accurate as reasonable and check the results.

Good luck!










