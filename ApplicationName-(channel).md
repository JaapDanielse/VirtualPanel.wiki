**Set the Application name and color in the right top corner of the panel.**<br>
To identify your application on the panel you can set it to show your application.

### Channel name:

_**<class style="color:Blue;">ApplicationName</class>**_

### Channel data:

|name |type|description|
|:------|:-------|:-----------------------|
|name |string, char[]| application name text |
|color |color string, char[]| text color |

### Examples:

`Panel.Send(ApplicationName, "MyApplication");`<br>
`Panel.Send(ApplicationName, "$BLACK");`<br>
`Panel.Sendf(ApplicationName, "MyApplication");`

### See also:

[Send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Send())<br>
[Sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.Sendf())<br>