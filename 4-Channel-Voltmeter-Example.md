_VirtualPanel V1.1.0 - Under Construction_
# (AVR) 4 Channel Voltmeter/Logger Example/Showcase

![MeterPanel](https://user-images.githubusercontent.com/21175753/85872831-96d76300-b7d0-11ea-97a1-e5ac38d2b4ef.png)

This example is dependent on the AVR processor architecture as used on, for instance, the Uno, Nano and Mega. It is primarily intended to show the VirtualPanel's possibilities.

But, although limited in its possibilities this sketch provides you with a usable (and useful) instrument.
This showcase demonstrates advance functionality that can be achieved using both old and new functions in VirtualPanel.
The application demonstrates the use of multiple screen layouts (Meter, Settings, Log view), context dependent info screens, reading and writing data specific sections (recording settings, alarm index, log data) and indexing the recorded alarm positions in the log.

### Features
A number of AVR architecture specific functions are used. To enable accurate measurements band gap calibration is implemented. Oversampling measurements is used to measure  2 extra bits - 12 bits (4096) values.
Application settings are saved in the EEPROM memory and restored on restart.

### Limitations
Working (in principal) on just the Arduino hardware you can only measure positive between 0v and approx. 5v.
All measurements use the same ground, and this is also the USB ground. Connecting via a USB isolation module(about $10) mitigates that problem.
The voltage scale can be stretched using voltage dividers (just a couple of resistors, _see:Attenuation_) but the common ground remains. 

## Settings
### Band Gap Calibration
The Arduino processor is relying on the USB voltage to measure using the Analog inputs. 
It measures its input values with this voltage as reference and and divides this in 1023 values.
The input voltage is expressed in then number of 1/2023's of the input voltage.
The USB standard allows for voltages between 4.40V and 5.25V. This makes quite a difference when measuring.
Now the Arduino processor has a feature called the Band Gap reference. This is based on the valence and conduction voltage levels of Silicon
and measures about 1.1 V. The "about" is depending on the specific implementation in your processor. It can vary quit a bit from processor to processor
but in the same processor it is fairly stable (there is dependency on temperature and voltage but...). 
Once you know it you can use it to calculate the USB Voltage.
To measure this this Application asks you to measure the voltage between ground and the AREF pin. 

![Calibrate](https://user-images.githubusercontent.com/21175753/85883267-ff2e4080-b7e0-11ea-94ce-e769d215535c.jpg)

This pin is a stabilized connection to the Arduino VCC.
The value you enter is used to calulate the actual Bandgap reference voltage. This is stored in the EEPROM and when you connect to a random USB port it is used to determine the voltage of this. 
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



### Alarms
For each channel you can set alarm voltages that go off when measurements go above the upper threshold or below the lower threshhold.

![UpperAlarm](https://user-images.githubusercontent.com/21175753/85886711-dc068f80-b7e6-11ea-9a8c-7353a5c9d2d0.jpg)

![LowerAlarm](https://user-images.githubusercontent.com/21175753/85884315-bbd4d180-b7e2-11ea-9f59-9bd3e3a28476.jpg)

### Digits
You can set the number of digits used in display and recording. The default is set to two which about the same as the practical accuracy.

![Digits](https://user-images.githubusercontent.com/21175753/85892661-9f8c6100-b7f1-11ea-98eb-72f766f7167c.jpg)

If you want to enhance accuracy _See: Linear Correction Function_

## Voltmeter

## Log View





## Linear Correction Function

