### Compiler Warnings
When compiling I set the warning level to "All" (IDE File > Preferences > Compiler warnings).
This will alert you to things that are not really correct and might cause errors that are hard to track.
The VirtualPannel and ArduinoPort library code including all examples were constructed to build without warnings.

I had a hard time finding where to set specific switches to control warning levels. Here an overview:<br>
AVR (Uno,Nano,Mega): `C:\Program Files (x86)\Arduino\hardware\arduino\avr\platform.txt`<br>
ESP8266: `C:\Users\...\AppData\Local\Arduino15\packages\esp8266\hardware\esp8266\2.7.1\platform.txt`<br>
ESP32: `C:\Users\...\AppData\Local\Arduino15\packages\esp32\hardware\esp32\1.0.4\platform.txt`<br>
SAM (Arduino Due): `C:\Users\...\AppData\Local\Arduino15\packages\arduino\hardware\sam\1.6.12\platform.txt`<br>
MEGA2560: `C:\Users\...\AppData\Local\Arduino15\packages\arduino\hardware\megaavr\1.8.6\platform.txt`<br>
