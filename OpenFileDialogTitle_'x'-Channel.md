_VirtualPanel V1.1.0 - Under Construction_

**Controls setting title on the opening file dialog**<br>
The panel supports 4 simultaneous files. Each file can be opened using a dialog.
The titles of these dialogs can be set to indicate the function of the file to be opened.
To set these titles four channels ar provided: (OpenFileDialogTitle_1 - OpenFileDialogTitle_4)<br>


_Reserved to the [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|string| Dialog title text |

### Example:
```C
Panel.send(OpenFileDialogTitle_1, "Open My Sketches data file");
Panel.send(OpenFile_1, "MyNewFile.txt"); // Opens file using dialog
```

### See also:
[File Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/File-Controls)<br>
[OpenFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/OpenFile_'x'-Channel)<br>
[ReadLineFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/ReadLineFile_'x'-Channel)<br> 
[WriteLineFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/WriteLineFile_'x'-Channel)<br> 
[ClearFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/ClearFile_'x'-Channel)<br> 
[DeleteFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/DeleteFile_'x'-Channel)<br> 