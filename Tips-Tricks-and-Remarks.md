# Miscellaneous Tips, Tricks and Remarks
 
### Communication Problems
The ArduinoPort protocol is a very simple protocol with only limited message checking  and a Fire and forget strategy.
This makes it fast and low cost (in time and code) and it works fine in almost all case, but in some cases I have seen it missing out, mostly because of overruns in the Arduino input buffer.
This often occurs when there is slider data coming from the panel while the Arduino is busy calculating the result of the previous slider value.
If this happens consider just storing the slider value and using the DynamicDisplay function to time the rendering of results. When the slider no longer moves you can switch the DynamicDisplay off again. An example of this can be found in the Logic Analyzer example/showcase.<br>
_See: [DynamicDisplay](https://github.com/JaapDanielse/VirtualPanel/wiki/DynamicDisplay-Channel),_
_[Logic Analyzer](https://github.com/JaapDanielse/VirtualPanel/wiki/Logic-Analyzer-Example)<br>_

### Compiler Warnings
When compiling I set the warning level to "All" (IDE File > Preferences > Compiler warnings).
This will alert you to things that are not really correct and might cause errors that are hard to track.
The VirtualPannel and ArduinoPort library code including all examples were constructed to build without warnings.

I had a hard time finding where to set specific switches to control warning levels. Here is an overview:<br>
AVR (Uno,Nano,Mega): `C:\Program Files (x86)\Arduino\hardware\arduino\avr\platform.txt`<br>
ESP8266: `C:\Users\...\AppData\Local\Arduino15\packages\esp8266\hardware\esp8266\2.7.1\platform.txt`<br>
ESP32: `C:\Users\...\AppData\Local\Arduino15\packages\esp32\hardware\esp32\1.0.4\platform.txt`<br>
SAM (Arduino Due): `C:\Users\...\AppData\Local\Arduino15\packages\arduino\hardware\sam\1.6.12\platform.txt`<br>
MEGA2560: `C:\Users\...\AppData\Local\Arduino15\packages\arduino\hardware\megaavr\1.8.6\platform.txt`<br>

### MultiPanel Tricks
When using multiple panels to build an application I often ran into the problem that after the PanelReset something was still sent to the panel from the old panel which of course was handled in the "new" panel. Mostly this was (static) display data. This can easily be avoided by only displaying under the condition we are still in the right panel.

```
// Actual Callback dispatching to OnePanelCallback() and TwoPanelCallback()
void PanelCallback(vp_channel event) 
{ 
  switch (PanelMode)
  {
    case ONE:
      OnePanelCallback(event); break;
    case TWO:
      TwoPanelCallback(event); break;
    default: break;
  }
}

// Panel One Callback
void OnePanelCallback(vp_channel event)
{ 
  switch (event) 
  {
    case PanelConnected: InitPanelOne(); break; 
    case Button_3, SwitchPanel(); break;
    ...
    default: break;
  }
  if( PanelMode == ONE) OneStaticDisplay();
}
```


