_VirtualPanel V1.1.0 - Under Construction_

**Controls Opening a File**<br>
The panel has 4 files their own channel (OpenFile_1 - OpenFile_4).<br>
Sending a 
- void symply opens a file dialog.
- dir. path only, sets dialog path.
- filename or wildcard + ext. opens or creates file via dialog.
- ext. sets dialog file filter.
- /f forces open/create w/o dialog if specified dir. / dialog dir. valid.

After the file opens an event is received on the same chanel: void (indicating the dialog as cancelled) or a line count
of the file opened.<br>
You must wait for this open result event before writing to the file to prevent data loss!<br> 

_Reserved to the [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|bool| Controls Display visibility. |
|string| File path string |

**Receive** 

|Type|Description|
|:---------|:-----------------------|
|int32_t| line count if file open |
|void| returned when file not open (dialog discard) |


### Example:

```C
Panel.send(Display_1, "$BLACK"); 
Panel.send(Display_1, "$SMALL"); 
Panel.sendf(Display_1, F("Sensor value: %d//%d"), SensorValue, ValueCount ); 

Panel.send(Display_1, "Double click me!"); 

PanelCallback(vp_channel event) { 
  switch (event) { 
    case Display_2: 
      Panel.send(Display_2, "Display 1 double clicked"); 
      break; 
  } 
} 
```


To set the default path 
```C
...
  char SketchPath[] = __FILE__; // get a string with the sketch file path (any file of the sketch)
  *(strrchr(SketchPath, '\\')+1)=0; // truncate to a path
  Panel.send(OpenFile_1, SketchPath); // set the path to the sketch directory

  Panel.send(OpenFile_1, "MyDataFile.txt/f"); // open file in sketch directory without dialog
...
```


As shown for Display_1 the sendf() function is particularly useful for displaying (multiple) values and text.
The F() macro helps reserving variable memory.<br> 


### See also:
[OpenFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/OpenFile_'x'-Channel)<br> 
[OpenFileDialogTitle_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/OpenFileDialogTitle_'x'-Channel)<br> 
[ReadLineFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/ReadLineFile_'x'-Channel)<br> 
[WriteLineFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/WriteLineFile_'x'-Channel)<br> 
[ClearFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/ClearFile_'x'-Channel)<br> 
[DeleteFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/DeleteFile_'x'-Channel)<br> 