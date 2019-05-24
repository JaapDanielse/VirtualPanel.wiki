To handle events from the panel in your own code you need to implement a local PanelCallback() function.
The name and structure void PanelCallback(int event, int type) is defined in VirtualPanel.h. <br>
The function will be called if an event is decoded by the the Panel.Receive() function.<br>
PanelCallback has two attributes, the event (channelid)  and the type (Type enum)<br>

In most cases you will not need to differentiate on the type so a switch on the channelid will do.<br>

### Declaration

`void PannelCallback(int event, int type);`

### Example

```C
void PanelCallback(int event, int type) { // Panel callback routine
  switch (event) {
    case PanelConnected: // Event received when connected to the panel
      Panel.Send(ApplicationName,"Minimal"); // Set the application name
      Panel.Send(Led_1,"$OFF"); // Led 1 off
      Panel.Send(Button_3,"on/off"); // Button 3 visible, text "on\noff"
      Panel.Send(Slider_1,"value"); // Slider 1 visible, text "value" (max slider default = 100)

      break;

    case Button_3: Power = !Power; break; // the led will be handled by StaticChange
    case Slider_1: ValueChange(Panel.vpr_int); break; // call routine to handle complex changes.

  }
  if( event != DynamicDisplay) StaticChange(); 
}
```

### See also
[Panel Variables](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel-Variables)
[Panel.Receive()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Receive()-Function)<br>
[PanelConnected](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelConnected-Channel)<br>
[Reset](https://github.com/JaapDanielse/VirtualPanel/wiki/Reset-Channel)<br>
[DynamicDisplay](https://github.com/JaapDanielse/VirtualPanel/wiki/DynamicDisplay-Channel)<br>
[UnixTime](https://github.com/JaapDanielse/VirtualPanel/wiki/UnixTime-Channel)
[Button_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/Button_'x'-Channel)
[Slider_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/Slider_'x'-Channel)
[PanelInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelInput_'x'-Channel)
[GraphButton_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphButton_'x'-Channel)
[GraphClick](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphClick-Channel)
[GraphRightClick](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphClick-Channel)
[GraphDoubleClick](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphClick-Channel)
[MonitorInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MonitorInput_'x'-Channel)
