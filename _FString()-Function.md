_VirtualPanel V1.1.0 - Under Construction (_FString() Overload)_

Helper function to translate a float to a string.
This function is a wrapper for the standard dtostrf() function but since it has  a char pointer output it can be used directly in Panel.sendf(). Furthermore instead of preceding spaces it delivers preceding zero's<br>
If the length value is set to 0 it will simply print the value without preceding zero's. 
The length property includes the '.' an the decimals.<br>
__FString() cannot be used on Arduino DUE_

To enable multiple _Fstring() functions in one sendf an overload with an external buffer parameter is available

### Declaration

`char * _FString(int32_t floatNumber, int16_t length, int16_t decimals);`

Overload with external buffer parameter<br>
`char * _FString(int32_t floatNumber, int16_t length, int16_t decimals, char * buffer);`

### Example

```C
float FloatValue = 123.456
Panel.sendf(Display_1, “Value %s”, _FString(FloatValue, 7, 2)); 
// output: "Value 0123.45"
```
Prints FloatValue using 5 chars, 3 of which are a ‘.’ and 2 decimals

```C
float FloatValue1 = 123.456
float FloatValue2 = 456.789
char ExtBuf[8]; // at least one more than 
Panel.sendf(Display_1, “Value %s - %s”, _FString(FloatValue1, 7, 2),_FString(FloatValue2, 7, 2, ExtBuf));  
// output: "Value 0123.45 - 456.78" (first one uses internal buffer)
```

### See also

[Panel.sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.sendf()-Function)<br>