_Under construction - VirtualPannel V1.2.0_

Reading a file in the normal asynchronous way can become quite complex.
This helper function allows to request data synchronously from the panel.
On return of your call the data is available... if all goes well.
Setback is that it can only be used for channels that respond directly: ReadLineFile_x and UnixTime.
The function passes un-requested events (e.g. Button, Slider, DynamicDisplay) through to PannelCallback().
If processing these takes too long a timeout will result.
The function cannot be used concurrently: On a call to PannelSyncRequest resulting in next call to PannelSyncRequest the latter will result in an error. 

Although convenient, PannelSyncRequest is a bit of a hack. To make SyncRequest reliable error handling should be done.
This however complicates things. In many cases it however will work without problems. A simple error check as shown in the example below will be sufficient. The Async construction is inherently more reliable.

### Declaration

`bool PannelSyncRequest(vp_channel event);`

Only allowed for ReadLineFile_x and UnixTime!

PannelSyncRequest indicates a boolean that indicates success (`true`) or an error (`fail`).
The built-in varable PanelSrqStatus contains the status after the call

|ResultCode|Return|Description|
|:---------|:-----|:-----------------------|
|vpsrq_Success|true| Successful operation|
|vpsrq_Timeout|false|Timeout occured|
|vpsrq_InvalidChannel|false|Channel other then ReadLineFile_x or UnixTime used |
|vpsrq_ConcurrencyErr|false|Concurrent use not supported |


### Example

```C
#include "VirtualPanel.h"

void setup() 
{
  Panel.begin();
}

void loop() 
{
  Panel.receive();
}

void PanelCallback(vp_channel event)
{
  switch (event)
  {
    case PanelConnected:
      Panel.send(Button_3, "open\nfile");
    break;
    
    case Button_3: 
      Panel.send(OpenFile_1, "");
    break;
    
    case OpenFile_1:
      ReadFile();
    break;
  }
}

void ReadFile()
{
  while(PanelSyncRequest(ReadLineFile_1) && Panel.vpr_type == vp_type::vp_string)
  {
    Panel.send(MonitorLog, Panel.vpr_string); 
  }
  if (PanelSrqStatus != vpsrq_Success) Panel.send(MonitorLog, "Error!"); 
  // the exact nature of the error is indicated in the PanelSrqStatus value.
}
```

### See also
[ReadLineFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/ReadLineFile_'x'-Channel)<br>
[UnixTime](https://github.com/JaapDanielse/VirtualPanel/wiki/UnixTime-Channel)<br>
[File Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/File-Controls)<br>
[Panel Variables](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel-Variables)<br>