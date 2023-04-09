**Controls Reading a File**<br>
The panel supports simultaneously reading and writing 4 files. To read these files a ReadLineFile_'x' channel is provided
for each of the files: (ReadLineFile_1 .. ReadLineFile_4).<br>
After open, the reading starts at line 1. Reading can be set to a specific line number by sending the requested line number as a uint32_t.<br>

_Examples:_
```C
// read next line
Panel.send(ReadLineFile_1);  

// set next line to read at 1000
Panel.send(ReadLineFile_1, (int32_t)1000);  
```
A line read can be no longer than 60 chars. Will be truncated if longer.<br>


After the file opens an event is received on the same channel: void (indicating the dialog as cancelled) or a line count
of the file opened.<br>
A ReadLine can only work after a FileOpen event is received.<br> 

_Reserved to the [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|void| read next line |
|int32_t| set next read line number. |

**Receive** 

|Type|Description|
|:---------|:-----------------------|
|string| line read |
|void| end of file |

### Example:
```C
Panel.send(OpenFile_1, ""); // Open file using dialog

PanelCallback(vp_channel event) 
{ 
  switch (event)
  {
    ...
    case OpenFile_1:
      if(Panel.vpr_type == vp_type::vp_long) 
      { // file is open
        Panel.sendf(MonitorLog, "File open"); // file was not opened
        Panel.send(ReadLineFile_1); // request next line form file
      }
      else
        Panel.sendf(MonitorLog, "File not open"); // file was opened
      break;

    case ReadLineFile_1:
      if (Panel.vpr_type == vp_type::vp_string) // check if not end of file
      {
        Panel.sendf(MonitorLog, "%s", Panel.vpr_string); // show in monitor
        Panel.send(ReadLineFile_1); // request next line form file_1
      }
      else
      {
        Panel.send(MonitorLog, "End Of File"); // show in monitor
      }
      break;

      default: break;
  } 
} 
```

### See also:
[File Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/File-Controls)<br>
[OpenFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/OpenFile_'x'-Channel)<br>
[OpenFileDialogTitle_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/OpenFileDialogTitle_'x'-Channel)<br> 
[WriteLineFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/WriteLineFile_'x'-Channel)<br> 
[ClearFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/ClearFile_'x'-Channel)<br> 
[DeleteFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/DeleteFile_'x'-Channel)<br>
[PanelSyncRequest()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelSyncRequest()-Function)<br>
[Basic Examples N](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#readfileclassic-n)<br>
[Basic Examples O](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#readfilesync-o) (_synchronous read PanelSyncRequest()_)<br>
[Basic Examples P](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#filedraw-p) (_read/write positioning_)<br>