_VirtualPanel V1.1.0 - Under Construction_
# (AVR) 4 Channel Voltmeter/Logger Example/Showcase


This example is dependent on the AVR processor architecture as used on, for instance, the Uno, Nano and Mega. It is primarily intended to show the VirtualPanel's possibilities.

But, although limited in its possibilities this sketch provides you with a usable (and useful) instrument.
This showcase demonstrates advance functionality that can be achieved using both old and new functions in VirtualPanel.
The application demonstrates the use of multiple screen layouts (Meter, Settings, Log view), context dependent info screens, reading and writing data specific sections (recording settings, alarm index, log data) and indexing the recorded alarm positions in the log.

A number of AVR architecture specific functions are used. To enable accurate measurements band gap calibration is implemented. Oversampling measurements is used to measure  2 extra bits - 12 bits (4096) values.
Application settings are saved in the EEPROM memory and restored on restart.
![MeterPanel](https://user-images.githubusercontent.com/21175753/85872831-96d76300-b7d0-11ea-97a1-e5ac38d2b4ef.png)


## Settings
### Band Gap Calibration
### Measure Interval
### Attenuation
### Alarms

## Voltmeter

## Log View






