_VirtualPanel V1.1.0 - Under Construction_

**Controls Writing a File**<br>
The panel supports reading and writing 4 simultaneous files. To write these files an WriteLineFile_'x' channel is provided
for each of the files: (WriteLineFile_1 - WriteLineFile_4).<br>
After open the writing starts at end of the file. Writing can be set to a specific line number by sending the requested line number as a uint32_t.
The next write will be to that line. When writing past the end of the file all intermediate lines will be created automatically. So if you open an new file, set the write counter at 1000 and write one line you will have a file with a 1000 lines.<br>
The first line in a file is line 1.<br>


_Examples:_
```C
// write next line
Panel.send(WriteLineFile_1, "Line to write");  

// set next line to write at 1000. (create intermediate lines if they don't exist
Panel.send(WriteLineFile_1, (int32_t)1000);  
```

After the file opens an event is received on the same channel: void (indicating the dialog as cancelled) or a line count
of the file opened.<br>
You must wait for this open result event before writing to the file to prevent data loss!<br> 

_Reserved to the [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|string| write sting to next line |
|int32_t| set next write line number. |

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
        for( long i=1; i <= 25; i++)
        {
           Panel.sendf(WriteLineFile_1, "Line %ld", i);
        }
      }
    break;
  } 
} 
```

### See also:
[File Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/File-Controls)<br>
[OpenFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/OpenFile_'x'-Channel)<br>
[OpenFileDialogTitle_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/OpenFileDialogTitle_'x'-Channel)<br> 
[ReadLineFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/ReadLineFile_'x'-Channel)<br> 
[ClearFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/ClearFile_'x'-Channel)<br> 
[DeleteFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/DeleteFile_'x'-Channel)<br> 