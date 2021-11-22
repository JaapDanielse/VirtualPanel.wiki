For both the send() and sendf() functions, overloads have been created to support the standard Arduino F() macro
for strings. This will allow you to maintain string data in the program memory rather than in the SRAM memory.<br>
_The F() macro cannot be used on Arduino DUE_

### Example:

`Panel.sendf(Display_1, F(“Value %d”), 10);`


### See also:

[Panel.send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.send()-Function)<br>
[Panel.sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.sendf()-Function)<br>
[Basic Examples L](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#fmacro-l)<br>
[Adafruit Learn](https://learn.adafruit.com/memories-of-an-arduino/optimizing-sram)<br>