The Panel.sendf() function alows you to send formatted string data to the Panel.

### Declaration

`  void Panel.sendf( int Channel-ID, char *format, ...);`

The output is always a string which is sent to the specified channel.<br>

### Formatting
sendf uses the standard printf formatting convention but with some limitations:

_%[flags][width]specifier_

**specifiers**

|specifier|specifies|type|
|--|--|--|
|%c| character |byte|
|%d| signed decimal |int16 / byte|
|%ld| long signed decimal |int32 |
|%u| unsigned decimal | int16 |
|%lu| long unsigned decimal | int32
|%o| unsigned octal|any|
|%x| unsigned hex |any|
|%s| string |char*|
|%f**| float|float|

`**` Not AVR supported. See: _Fstring()

**flags**

| flag | meaning|
|---|------------|
| - |left justify|
| + |force sign |
| 0 | pad zero’s|
<br>

`sendf("%d", 10);` results in 10<br>
`sendf("%04d", 10);` results in 0010<br>
`sendf("%+04d", 10);` results in +0010<br>

The float (%f) is not supported on AVR (Uno, Nano, Mega … ) architecture.<br>
To print a float use Send(); or translate to a string using the standard dtostrf() function.<br>

Within VirtualPanel a helper function is available that wraps dtostrf() as a char * function that can be used 
directly in the Sendf(). Furthermore it implements leading zero's instead of spaces.<br>
_The _FString() function cannot be used on Arduino DUE_


`char * _FString(floatNumber, StringSize, Decimals)`

So `Panel.sendf(Display_1, “Value %s”, _FString((float)123.456, 7, 2);` results in "Value  0123.45"  
Note that the "." counts in the string length.

### F() Macro
In both Send() and sendf() the F() macro for strings is allowed. This will force the string to be placed in program memory. _The F() macro cannot be used on Arduino DUE_

`Panel.sendf(Display_1, F(“Value %d”), 10);`

### Examples:

```C
Panel.sendf (Display_1, “Test %d”, 10) // output: Test 10
Panel.sendf(Display_1, “Test %03d”, 10) // output: Test 010
Panel.sendf(Display_1, “Test %+d”, 10) // output: Test +10
Panel.sendf(Display_1, F(“Value %d”), 10); // output: Value 10
Panel.sendf(Display_1, “Value %s”, _FString((float)123.456, 7, 2); // : Value  0123.45
```

### See also:
[Panel.send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.send()-Function)<br>
[_FString()](https://github.com/JaapDanielse/VirtualPanel/wiki/_FString()-Function)<br>
[F() Macro](https://github.com/JaapDanielse/VirtualPanel/wiki/F()-Macro)<br>
[Basic Examples B](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#slider-b)<br>

