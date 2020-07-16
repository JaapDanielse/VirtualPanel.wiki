Reading a file in the normal asynchronous way can become quite complex.
This helper function allows to request data synchronously from the panel.
On return of your call the data is available... if all goes well.
Setback is that it can only be used for channels that respond directly: ReadLineFile_x and UnixTime.
The function passes un-requested events (e.g. Button, Slider, dynamic display) through to PannelCallback().
If processing these takes too long a timeout will result.


### Declaration

`bool PannelSyncRequest(vp_channel event);`

Only allowed for ReadLineFile_x and UnixTime!

PannelSyncRequest indicates a boolean that indicates success (`true`) or an error (`fail`).
The built-in varable PanelSrqStatus contains the status after the call
vpsrq_Success
vpsrq_Timeout
vpsrq_InvalidChannel / vpsrq_ConcurrencyErr
  vpsrq_Success,
  vpsrq_Timeout,
  vpsrq_InvalidChannel,
  vpsrq_ConcurrencyErr
### Example

```C
void ReadFile()
{
  while(PanelSyncRequest(ReadLineFile_1) && Panel.vpr_type == vp_type::vp_string)
  {
    Panel.send(MonitorLog, Panel.vpr_string);
  }
  if (PanelSrqStatus != vpsrq_Success) Panel.send(MonitorLog, "Error!");
}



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