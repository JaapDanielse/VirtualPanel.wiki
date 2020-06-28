_VirtualPanel V1.1.0 - Under Construction_
# (AVR) 4 Channel Voltmeter/Logger Example/Showcase

![MeterPanel](https://user-images.githubusercontent.com/21175753/85872831-96d76300-b7d0-11ea-97a1-e5ac38d2b4ef.png)

[4ChannelVoltmeter_QuickReference.pdf](https://github.com/JaapDanielse/VirtualPanel/files/4842858/4ChannelVoltmeter_QuickReference.pdf)

This example is dependent on the AVR processor architecture as used on, for instance, the Uno, Nano and Mega. It is primarily intended to show the VirtualPanel's possibilities.

Although limited in its possibilities, this sketch provides you with a usable (and useful) instrument.
This showcase demonstrates advanced functionality that can be achieved using both old and new (V1.1) functions in VirtualPanel.
The application demonstrates the use of multiple screen layouts (Meter, Settings, Log view), context dependent info screens, reading and writing data specific sections (recording settings, alarm index, log data) and indexing the recorded alarm positions in the log.

### Features
A number of AVR architecture specific functions are used. To enable accurate measurements bandgap calibration is implemented. Oversampling measurements is used to measure  2 extra bits - 12 bits (4096) values.
Application settings are saved in the EEPROM memory and restored on restart.

### Limitations
Working (in principal) on just the Arduino hardware you can only measure positive between 0v and approx. 5v.
All measurements use the same ground, and this is also the USB ground. Connecting via a USB isolation module(about $10) mitigates that problem.
The voltage scale can be stretched using voltage dividers (just a couple of resistors, _see:Attenuation_) but the common ground remains. 

## Settings
![Settings](https://user-images.githubusercontent.com/21175753/85898929-7d98db80-b7fd-11ea-8851-eff267408696.jpg)

### Band Gap Calibration
The Arduino processor is relying on the USB voltage to measure using the Analog inputs. 
It measures its input values with this voltage as reference and and divides this in 1023 values.
The input voltage is expressed in the number of 1/2023's of the input voltage.
The USB standard allows for voltages between 4.40V and 5.25V which makes quite a difference when measuring.
Now the Arduino processor has a feature called the Bandgap reference. This is based on the valence and conduction voltage levels of Silicon
and measures about 1.1 V. The "about" is depending on the specific implementation in your processor. It can vary quit a bit from processor to processor
but in the same processor it is fairly stable (there is dependency on temperature and voltage but...). 
Once you know it you can use it to calculate the USB Voltage.
To measure this this Application asks you to measure the voltage between ground and the AREF pin. 

![Calibrate](https://user-images.githubusercontent.com/21175753/85883267-ff2e4080-b7e0-11ea-94ce-e769d215535c.jpg)

This pin is a stabilized connection to the Arduino VCC.
The value you enter is used to calulate the actual Bandgap reference voltage. This is stored in the EEPROM and when you re-connect to a random USB port after calibration it is used to determine the ports voltage. 
Measurements are made using the calibrated value and are (fairly) accurate up to about a 1/100 V.

### Measure Interval
The application measures all channels constantly. These measurements are displayed and recorded only on set intervals (default 250ms)
The interval can be set from 100ms to 2000ms.

![Interval](https://user-images.githubusercontent.com/21175753/85875598-c38d7980-b7d4-11ea-9a72-115ab1ad8130.jpg)

If an alarm occurs within the interval the highest/lowest value is maintained and displayed or recorded.

### Attenuation
If desired the range of the measurements can extended by using a voltage divider. Using a few resistors the range can be extended up to 4 times
(approx. 20V). This can be done separately for each channel. 

![attenuation](https://user-images.githubusercontent.com/21175753/85883403-34d32980-b7e1-11ea-9414-f766fd944445.jpg)

See schematic below.

![voltage divider](https://user-images.githubusercontent.com/21175753/85901696-af607100-b802-11ea-93e2-75322ac14ed3.png)

R1 and R2 connect the input to ground. These should have relatively high values (10kOhm or more).
If they have the same value the voltage is divided by two. (Attenuation 2x, approx 10V.) 
R3 is optional but protects the Analog pin against over voltage. Again 10kOhm is a good value).

### Alarms
For each channel you can set alarm voltages that go off when measurements go above the upper threshold or below the lower threshhold.

![UpperAlarm](https://user-images.githubusercontent.com/21175753/85886711-dc068f80-b7e6-11ea-9a8c-7353a5c9d2d0.jpg)

![LowerAlarm](https://user-images.githubusercontent.com/21175753/85884315-bbd4d180-b7e2-11ea-9f59-9bd3e3a28476.jpg)

### Digits
You can set the number of digits used in display and recording. The default is set to two which about the same as the practical accuracy.

![Digits](https://user-images.githubusercontent.com/21175753/85892661-9f8c6100-b7f1-11ea-98eb-72f766f7167c.jpg)

If you want to enhance accuracy _See: Linear Correction Function_

## Voltmeter
The voltmeter supports 4 channels (A0 - A3) Measured values can be recorded. 
During recording Channels cannot be enabled or disabled and settings cannot be changed. 
In the image on the top of this page controls are described.
From the meter panel the settings panel and the logview panel van be activated.
Each panel has its own info panel. Both the info panel and the graph panel can be toggled on and off.

### Channel Names
In the graph Panel the graph labels show the channel names (default CH1 - CH4) these can be changed by double clicking the label.
The channels names are also displayed in the graph panel and stored as settings and as part of the recording.

### Alarms
If a measured value goes over the upper alarm value or below the lower alarm value the value is displayed as red (high) or blue (low).
If the threshold values are exceeded during a display interval the highest or lowest value is retained.

### Alarm Lines
When alarms are set an extra button appears on the left of the graph panel. This allows to display or hide alarm lines in the graph panel.
Alarm lines represent only set alarms. If an alarm is set to 0 it will not be shown. An alarm line starts with a channel color section to indicate the channel it belongs to. 

## Log View
![LogViewPanel](https://user-images.githubusercontent.com/21175753/85900938-f8afc100-b800-11ea-9baf-7444bc31320a.png)

In log view mode you can view a recording made. 
You simply open a previously recorded log file and then play or page through it.
You can also search for the next or previous alarm condition.

## Linear Correction Function
In the application is a linear correction function implemented that brings the displayed values closer to reality (at least my DMM's reality).
I found that a series of Arduino's I tested could use the same correction parameters. This might not always be the case.
So here is how to fine-calibrate.

This requires a bit of coding and careful measurements and calculations.
In the main module code you find:
```C
const float SlopeCorrection  = 0.998336;  // linear correction function a (y=ax+b) where x = v-measured and y=displayed
const float OffsetCorrection = 0.012479;  // linear correction function b

//const float SlopeCorrection  = 1.0;  // use these lines when re-calibrating slope
//const float OffsetCorrection = 0.0;  // 
```
Change this to use the out commented values (1.0 and 0.0)
Now connect a voltage source of about 1.0V - 1.5V to an un-attenuated channel and measure with both a DMM and the application.
Write down the values as D1 and A1.
Do the same with a voltage of between 3.5 and 4.5 volts. Write down the values as D2 and A2.
Now we will construct a linear function (y=ax+b) that transforms input (A) = x into display value (D) = y.

To find a (SlopeCorrection) calculate **(D2 - D1) / (A2 - A1)** _(should be close to 1)_

To find b (OffsetCorrection) calculate **D2 - (A2 * SlopeCorrection)** _(should be close to 0)_

Now fill the found values into the code as accurate as reasonable and check the results.

Good luck!










