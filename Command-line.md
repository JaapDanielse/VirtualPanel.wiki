VirtualPanel.exe has two optional command line parameters: **port** and **speed**.

## Port
Format: `port={comport}`<br> 
{comport} must be a proper comport name starting with COM followed by a number.<br> 
Example `port=COM3`

## Speed
Must be used in combination with `Panel.begin({baud})`.<br>
Format: `speed={baud}`
{baud} can be any supported baud rate:<br>
1200, 2400, 4800, 9600, 19200, 31250, 38400, 57600, 74880, 115200*, 230400, 250000**.<br> 
\* default = 115200 baud.<br>
\** practical maximum 250000 baud. Not all boards can handle this!<br>
Example `speed=9600`<br>

## Shortcut
To use the command line parameters, create a shortcut by dragging and dropping VirtualPanel.exe while holding the Alt key.<br>
Then edit the shortcut properties (right mouse button > properties) and add the desired parameters after the target string.

![ShortcutCommandLine 2](https://github.com/user-attachments/assets/903dba87-4860-4c7b-80e8-807c47f9ca5d)

