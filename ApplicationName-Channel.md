**Set the Application name and color in the right top corner of the panel.**<br>
To identify your application on the panel you can set it to show your application.

_Reserved to the [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)_

### Channel data:

**Send**

|Type|Description|
|:---------|:-----------------------|
|string| Changes application name text. |
|[Color](https://github.com/JaapDanielse/VirtualPanel/wiki/Color)| Changes text color. |

**Receive** 

|Type|Description|
|:---------|:-----------------------|
|void| When label is clicked. |


### Examples:
```C
Panel.Send(ApplicationName, "MyApplication");
Panel.Send(ApplicationName, "$BLACK");
Panel.Sendf(ApplicationName, "MyApplication %d", version);
```

### See also:

[Send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Send()-Function)<br>
[Sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Sendf()-Function)<br>
[Main Panel Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel-Controls)<br>