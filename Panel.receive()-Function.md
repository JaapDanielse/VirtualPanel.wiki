Panel receive checks for incoming data on the serial port and handles the protocol to decode messages.
When a message is received the PanelCalback() function which you need to create within your Arduino application
is called. For details on this see: [PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback()-Function).<br>
The Panel.Receive() function will typically be in the Arduino loop() function.<br>
It can however, if needed be called from other parts of your application. For this you can also consider the
[Panel.Delay()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Delay()-Function) function.<br>
The receive function must be called on a regular basis to enable control from the panel.

### Declaration

`void Panel.Receive();`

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
[Panel.Delay()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Delay()-Function)<br>
