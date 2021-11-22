To handle events from the panel in your own code you need to implement a local PanelCallback() function.
The name and structure void PanelCallback(vp_channel event) is defined in VirtualPanel.h. <br>
The function will be called if an event is decoded by the the Panel.receive() function.<br>
PanelCallback has one attribute, the event (channelid)<br>

### Declaration

`void PannelCallback(vp_channel event);`

### Example

```C
void PanelCallback(vp_channel event) { // Panel callback routine
  switch (event) {
    case PanelConnected: // Event received when connected to the panel
      Panel.send(ApplicationName,"Minimal"); // Set the application name
      Panel.send(Led_1,"$OFF"); // Led 1 off
      Panel.send(Button_3,"on/off"); // Button 3 visible, text "on\noff"
      Panel.send(Slider_1,"value"); // Slider 1 visible, text "value" (max slider default = 100)

      break;

    case Button_3: Power = !Power; break; // the led will be handled by StaticChange
    case Slider_1: ValueChange(Panel.vpr_int); break; // call routine to handle complex changes.
    default: break; // default must be present to avoid warnings.
  }
  if( event != DynamicDisplay) StaticChange(); 
}
```

### See also
[Panel Variables](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel-Variables)<br>
[Panel.receive()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.receive()-Function)<br>
[PanelConnected](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelConnected-Channel)<br>
[Reset](https://github.com/JaapDanielse/VirtualPanel/wiki/Reset-Channel)<br>
[DynamicDisplay](https://github.com/JaapDanielse/VirtualPanel/wiki/DynamicDisplay-Channel)<br>
[UnixTime](https://github.com/JaapDanielse/VirtualPanel/wiki/UnixTime-Channel)<br>
[Button_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/Button_'x'-Channel)<br>
[Slider_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/Slider_'x'-Channel)<br>
[PanelInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelInput_'x'-Channel)<br>
[GraphButton_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphButton_'x'-Channel)<br>
[GraphClick](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphClick-Channel)<br>
[GraphRightClick](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphClick-Channel)<br>
[GraphDoubleClick](https://github.com/JaapDanielse/VirtualPanel/wiki/GraphClick-Channel)<br>
[MonitorInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MonitorInput_'x'-Channel)<br>
[Basic Examples A](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#button-a)<br>
