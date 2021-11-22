Executing the Panel.begin() function initializes the Panel Library and more specifically the ArduinoPort libray on which the VirtualPanel library is built. Although the underlying ArduinoPort function allows more parameters, for use with VirtualPanel the setting is 115200 baud on the standard Serial port.
The Panel.begin function must be executed in the Arduino setup() function.

### Declaration

`void Panel.begin();`


### Example

```C
void setup() {
  Panel.begin(); // Initialize the panel communications
}
```

### See also

[Panel.receive()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Receive()-Function)<br>
[Panel.send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Send()-Function)<br>
[Panel.sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Sendf()-Function)<br>
[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback()-Function)<br>
[Basic Examples A](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#button-a)<br>
