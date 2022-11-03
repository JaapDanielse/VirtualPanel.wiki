The Panel.delay() function allows to check incoming messages during a delay.
If messages are received the delay will return with a true.<br>
You can opt to handle the incoming messages during the delay by setting the receive flag to true which will result in calling Panel.Receive() if any serial data was received.<br>
This can cause a less precise delay time.<br>
Delay can also be used with a 0 value.

### Declaration

`bool Panel.delay(int16_t milliseconds, bool receive);`

### Example

```C
void setup() {
  if (Panel.delay(1000, true)) break; // delay 1000 milliseconds, handle incoming messages but break if any occured.
}
```

### See also

[Panel.receive()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.receive()-Function)<br>
[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback()-Function)<br>
