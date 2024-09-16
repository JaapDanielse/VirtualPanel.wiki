Reading a file in the normal asynchronous way can become quite complex.
This helper function allows to request data synchronously from the panel.
On return of your call the data is available... if all goes well.
Setback is that it can only be used for channels that respond directly: ReadLineFile_x and UnixTime.
The function passes un-requested events (e.g. Button, Slider, DynamicDisplay) through to PannelCallback().
If processing these takes too long a timeout will result.<br>
A mitigation of this can be created by blocking (specific) events during FileRead.<br>
The function cannot be used concurrently: On a call to PannelSyncRequest resulting in next call to PannelSyncRequest the latter will result in an error. 

Although convenient, PannelSyncRequest is a bit of a hack. To make SyncRequest reliable error handling should be done.
This however complicates things. In many cases it will work without problems and a simple error check as shown in the example below will be sufficient. The Async construction is inherently more reliable.

### Declaration

`bool PannelSyncRequest(vp_channel event);`

Note: There is _no_ dot between Panel and SyncRequest!<br>
Only allowed for **PannelConnected**, **UnixTime** and **ReadLineFile_x**! 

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

bool BlockEvents = false; 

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
  if(BlockEvents) return; // block events during FileRead. (Or you can let trough what is really required)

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

    default: break;
  }
}

void ReadFile()
{
  BlockEvents = true;
  while(PanelSyncRequest(ReadLineFile_1) && Panel.vpr_type == vp_type::vp_string)
  {
    Panel.send(MonitorLog, Panel.vpr_string); 
  }
  BlockEvents = false;

// The next section can be used to determine if there was a problem and, if so, what the cause of the problem was.
// In most cases this is not needed. The Event blocking done in this example will prevent timeouts 
// (unless your computer is extremely busy).

  if (PanelSrqStatus != vpsrq_Success)
  {
    Panel.sendf(MonitorLog, "Error! %d", PanelSrqStatus); // might not be needed (try and find out)
    
    switch (PanelSrqStatus) 
    {
      case vpsrq_Success: 
        Panel.send(MonitorLog, "Succes"); // OK!
        break;
        
      case vpsrq_Timeout: 
        Panel.send(MonitorLog, "Timeout"); // You could retry but need to reposition the read first.
        break;

      case vpsrq_ConcurrencyErr: 
        Panel.send(MonitorLog, "Concurrency Error"); // Indicator of a programming error
        break;

      case vpsrq_InvalidChannel: 
        Panel.send(MonitorLog, "InvalidChannel"); // Indicator of a programming error
        break;
    }
  }
}
```

### See also
[ReadLineFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/ReadLineFile_'x'-Channel)<br>
[PanelConnected](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelConnected-Channel)<br>
[UnixTime](https://github.com/JaapDanielse/VirtualPanel/wiki/UnixTime-Channel)<br>
[File Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/File-Controls)<br>
[Panel Variables](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel-Variables)<br>
[Basic Examples O](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#readfilesync-o)<br>