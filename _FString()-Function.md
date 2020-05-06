Helper function to translate a float to a string.
This function is a wrapper for the standard dtostrf() function but since it has  a char pointer output it can be used directly in Panel.sendf(). Furthermore instead of preceding spaces it delivers preceding zero's<br>
If the length value is set to 0 it will simply print the value without preceding zero's. 
The length property includes the '.' an the decimals.<br>
__FString() cannot be used on Arduino DUE_

### Declaration

`char * _FString(int32_t floatNumber, int16_t length, int16_t decimals);`

### Example

```C
float FloatValue = 123.456
Panel.sendf(Display_1, “Value %s”, _FString(FloatValue, 7, 2));  // output: "Value 0123.45"
```
Prints FloatValue using 5 chars, 3 of which are a ‘.’ and 2 decimals

### See also

[Panel.sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.sendf()-Function)<br>