### File Control Overview
File controls allow you to read and write files from the Arduino.
This is done in a way to make things as simple as possible but allow for maximum flexibility at the same time.

If you want to open a file you can simply do this by sending a 'empty-string' message to the panel. 
A dialog will open and you can select a file. You receive the number of lines in the file as a result. 
After this you can read and write. You read from the beginning and write at the end. 
If a read is done past the end of the file a'void' is returned.

### Write File
You can write to an open file similar to writing to a display. If the file is not open writes will be ignored.<br>
Write file can only handle strings.<br>

See: [Examples WriteFile (M)](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#writefile-m)<br>

### Read File
While writing is quite straight forward, reading is a bit more complicated because you have to request a line and wait for it to come in through a panel event.

![CallbackRead](https://user-images.githubusercontent.com/21175753/91636719-27196a80-ea03-11ea-9fba-f5767cf15fa9.jpg)<br>
In this diagram you can see what needs to happen.
1. A button is pressed to indicate a file needs to be opened.
2. The button event comes into the callback routine and an OpenFile is sent to the panel.
3. The panel opens the file and sends an OpenFile event with the number of lines in the file.<br>
A ReadLine request is sent.
4. The panel reads the line and sends back a ReadLine event with the line's content.<br>
A new line can be requested immediately hereafter and will again result in a ReadLine event.<br>

See: [Examples Read File Classic (N)](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#readfileclassic-n)<br>

### Read File using PanelSyncRequest()
A more convenient (but possibly less reliable) function [PanelSyncRequest()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelSyncRequest()-Function) allows to read files synchronously<br>

![SyncRequestRead-2](https://user-images.githubusercontent.com/21175753/111342199-81fe7080-867a-11eb-8a8f-56269835c63c.jpg)<br>

In this diagram you can see what needs to happen.
1. A button is pressed to indicate a file needs to be opened.
2. The button event comes into the callback routine and an OpenFile is sent to the panel.
3. The panel opens the file and sends an OpenFile event with the number of lines in the file.<br>
Handling this event a local function to read the file function is called.<br>
4. The read file function uses PanelSyncRequest() function to request a read and get the answer back directly.<br>

See: [Examples Read File Sync (O)](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#readfilesync-o)<br>

### Read and Write positioning
More complex operations are possible by changing the read or write position. 
This is done by sending a read or write with a 'int32_t' containing the desired line number to the panel. 
The next read or write will be from or to that line.
When writing, all intermediate lines will be created automatically. 
So if you open an new file, set the write counter at 1000 and write a line you will have a file with a 1000 lines. 

### Open direct or via dialog
To open a file you can pass a file path, filename or file extension this will be passed to the dialog. Sending a directory path will set the default directory. And finally you don't need to go through a dialog to open or create a file.

### Clear and delete
There are also options to clear an open file or delete it.
You don't need to close a file. It is closed automatically when nothing is written to it.
Opening a new file on the same channel will also close the old file automatically and open the new one. 

### OpenFile
Requests opening a file. There can be four files open at one time.<br>
Reserved Channel: [OpenFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/OpenFile_'x'-Channel)

### FileOpenDialog
Sets the title of the file dialog to identify the function of the file you are opening.<br>
Reserved Channel: [OpenFileDialogTitle_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/OpenFileDialogTitle_'x'-Channel)

### ReadLineFile
Reads a line from one of the files or sets the desired read position.<br>
Reserved Channel: [ReadLineFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/ReadLineFile_'x'-Channel)

### WriteLineFile
Writes a line to one of the files or sets the desired write position.<br>
Reserved Channel: [WriteLineFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/WriteLineFile_'x'-Channel)

### ClearFile
Clears the content of a file. Read and Write positions are reset to line 1.<br>
Reserved Channel: [ClearFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/ClearFile_'x'-Channel)

### DeleteFile
Delete a file.<br>
Reserved Channel: [DeleteFile_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/DeleteFile_'x'-Channel)

### PanelSyncRequest() Function
Request a ReadLineFile_x and wait for the result.<br>
[PanelSyncRequest()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelSyncRequest()-Function)<br>

### See also:
[Basic Examples M](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#writefile-m) (_write_)<br>
[Basic Examples N](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#readfileclassic-n) (_read classic_)<br>
[Basic Examples O](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#readfilesync-o) (_read synchronous_)<br>
[Basic Examples P](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#filedraw-p) (_read / write positioning_)<br> 


