The Panel.Sendf() function alows you to send formatted string data to the Panel.
The function declaration is:<br>

`  Panel.Sendf( int Channel-ID, char *format, ..);`

The output is always a string which is sent to the specified channel.<br>
Sendf uses the standard printf formatting convention.

_%[flags][width][length]specifier_

**specifiers**

|specifier| specifies  |
|---------|---|
|%d| signed decimal |
|%ld| unsigned int32 |
|%u| unsigned decimal |
|%o| unsigned octal |
|%x| unsigned hex |
|%c| character |
|%s| string |


**flags**

| flag | meaning|
|---|------------|
| - |left justify|
| + |force sign |
| 0 | pad zero’s|
<br>

Float is not supported on AVR (Uno, Nano, Mega … )<br>
Then use: **dtostrf()**<br>
`char outstr[10];`
`dtostrf(floatNumber, length, decimals, outstr);`<br>
and Panel.sendf using “%s”<br>


Or the **_FString()** helper function.
`char * _FString(floatNumber, length, decimals);`<br>
again with Panel.sendf using “%s”

**Example:**
`Panel.Sendf(Display_1, “Value %s” , _FString(FloatValue, 5, 2);`
Prints FloatValue using 5 chars, 3 of which are a ‘.’ and 2 decimals.<br>

### F() Macro
In both Send() and Sendf() the F() macro for strings is allowed. This will force the string to be placed in program memory.
**Example:**
Panel.Sendf(Display_1, F(“Value %d”), 10);

### Examples:

```C
Panel.Sendf (Display_1, “Test %d”, 10) // output: Test 10
Panel.Sendf(Display_1, “Test %03d”, 10) // output: Test 010
Panel.Sendf(Display_1, “Test %+d”, 10) // output: Test +10
```


### See also:
  * [Panel.Send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Send()-Function)
  * [Panel.Sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Sendf()-Function)


