Executing the Panel.Init function initializes the Panel Library and more specifically the ArduinoPort libray on which the VirtualPanel library is built. Although the underlying ArduinoPort function allows more parameters, for use with VirtualPanel the standard setting is Serial(0) port 115200 baud.
The Panel.Init function must be executed in the Arduino setup() function.


### Example

```C
void loop() {
  Panel.Receive(); // Handle incoming panel data (must be in the loop)
...
}
```

### See also

[Panel.Init()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Init()-Function)<br>
[Panel.Receive()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Receive()-Function)<br>
[Panel.Send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Send()-Function)<br>
[Panel.Sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Sendf()-Function)<br>
[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback()-Function)<br>
