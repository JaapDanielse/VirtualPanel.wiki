**On connection the panel generates a (void) PannelConnected event**<br>
This allows the Arduino to initialize the panel.<br>

_Reserved to the [Application Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Application-Controls)_

### Channel data:

**Receive** 

|Type|Description|
|:---------|:-----------------------|
|void| On connect event. |
|true| When already connected. (for SyncRequest)|


### Example:
Normal use in callback routine:<br>
```C
PanelCallback(vp_channel event) { 
  switch (event) {
    case PanelConnected:
      Panel.sendf(Button_1, "on\noff");
      break;
    ...
  }
}
```

Use with PanelSyncRequest(): <br>
```C
if(PanelSyncRequest(PanelConnected)) // if panel connected
{
  ...
}
```
The result is true when the PanelConnected message was received. Otherwise false because of timeout.<br>
Do not use this in a while{} waiting for connection! It will prevent the connection.<br>


### See also:

[PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback()-Function)<br>
[PanelSyncRequest()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelSyncRequest()-Function)<br>
[Basic Examples A](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#button-a)<br>