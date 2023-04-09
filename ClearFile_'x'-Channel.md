**Controls clearing a File**<br>
The panel supports reading and writing 4 files simultaneously. To clear these files a ClearFile_'x' channel is provided
for each of the files: (ClearFile_1 ... ClearFile_4).<br>
After open, the sending of a 'void' to the ClearFile_'x' channel removes all data lines from the file and resets the read and write pointers to line 1.<br>

_Examples:_
```C
// read next line
Panel.send(ClearFile_1);  
```

After the file opens, an event is received on the same channel: void (indicating the dialog as cancelled) or a line count
of the file opened.<br>
You must wait for this open result event before clearing the file.<br> 

_Reserved to the [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|void| Clear file|

### Example:
```C
Panel.send(OpenFile_1, ""); // Open file using dialog

PanelCallback(vp_channel event) 
{ 
  switch (event)
  {
    case OpenFile_1:
      // write a file 
      if(Panel.vpr_type == vp_type::vp_long) 
      {
        Panel.send(ClearFile_1); // clear the file

        for( long i=1; i <= 25; i++)
        {
           Panel.sendf(WriteLineFile_1, "Line %ld", i);
        }
      }
      break;
    ...
  } 
} 
```

### See also:
[File Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/File-Controls)<br>
[OpenFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/OpenFile_'x'-Channel)<br>
[OpenFileDialogTitle_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/OpenFileDialogTitle_'x'-Channel)<br> 
[ReadLineFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/ReadLineFile_'x'-Channel)<br> 
[WriteLineFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/WriteLineFile_'x'-Channel)<br> 
[DeleteFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/DeleteFile_'x'-Channel)<br> 
[Basic Examples M](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#writefile-m)<br>