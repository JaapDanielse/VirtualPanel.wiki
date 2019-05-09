Executing the Panel.Init function initializes the Panel Library and more specifically the ArduinoPort libray on which the VirtualPanel library is built. Although the underlying ArduinoPort function allows more parameters, for use with VirtualPanel the standard setting is Serial(1) port 115200 baud.
The Panel.Init function must be executed in the Arduino setup() function.


### Example

```C
void setup() {
  Panel.Init(); // Initialize the panel communications
}
```