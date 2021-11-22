**Controls deleting a File**<br>
The panel supports reading and writing 4 simultaneous files. To delete a file a DeleteFile_'x' channel is provided
for each of the files: (DeleteFile_1 - DeleteFile_4).<br>
After open the sending a void to the DeleteFile_'x' channel deletes the file and closes the file handle.

_Examples:_
```C
// delete the open file
Panel.send(DeleteFile_1);  
```

After the file opens an event is received on the same channel: void (indicating the dialog as cancelled) or a line count
of the file opened.<br>
You must wait for this open result event before deleting the file.<br> 

_Reserved to the [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|void| Delete file|

### Example:
```C
Panel.send(OpenFile_1); // Open file using dialog

PanelCallback(vp_channel event) 
{ 
  switch (event)
  {
    case OpenFile_1:
      // write a file 
      if(Panel.vpr_type == vp_type::vp_long) 
      {
        Panel.send(DeleteFile_1); // clear the file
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
[ClearFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/ClearFile_'x'-Channel)<br>
[Basic Examples M](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#writefile-m)<br> 