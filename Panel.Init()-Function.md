Executing the Panel.Init function initializes the Panel Library and more specifically the ArduinoPort libray on which the VirtualPanel library is built. Although the underlying ArduinoPort function allows more parameters, for use with VirtualPanel the standard setting is Serial(0) port 115200 baud.
The Panel.Init function must be executed in the Arduino setup() function.

### Declaration

`void Panel.Init();`


### Example

```C
void setup() {
  Panel.Init(); // Initialize the panel communications
}
```

### See also

[Panel.Init()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Init())<br>
[Panel.Receive()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Receive())<br>
[Panel.Send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Send())<br>
[Panel.Sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Sendf())<br>
[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback())<br>
