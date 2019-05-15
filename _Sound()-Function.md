The _Sound function allows you to pack a duration int  and a frequency int in an unsigned long to express one beep command.

### Declaration

`uint32_t _Sound(int16_t freq, int16_t dur);`

### Example

```C
Panel.Send(Beep, _Sound(300, 250); // Beep 300 Hz, 250 milliseconds
```

### See also

[Beep](https://github.com/JaapDanielse/VirtualPanel/wiki/Beep-Channel)<br>
[Panel.Send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Send()-Function)<br>