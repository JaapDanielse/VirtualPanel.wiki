Panel receive checks for incoming data on the serial port and handles the protocol to decode messages.
When a message is received the PanelCalback() function which you need to create within your Arduino application
is called. For details on this see: [PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback()-Function).<br>
The Panel.receive() function will typically be in the Arduino loop() function.<br>
It can however, if needed be called from other parts of your application. For this you can also consider the
[Panel.delay()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.delay()-Function) function.<br>
The receive function must be called on a regular basis to enable control from the panel.

### Declaration

`void Panel.receive();`

### Example

```C
void loop() {
  Panel.receive(); // Handle incoming panel data (must be in the loop)
...
}
```

### See also

[Panel.begin()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.begin()-Function)<br>
[Panel.receive()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.receive()-Function)<br>
[Panel.send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.send()-Function)<br>
[Panel.sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.sendf()-Function)<br>
[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback()-Function)<br>
[Panel.delay()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.delay()-Function)<br>
[Basic Examples A](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#button-a)<br>