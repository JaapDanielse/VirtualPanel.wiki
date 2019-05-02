**Set the Application name and color in the right top corner of the panel.**<br>
To identify your application on the panel you can set it to show your application.

Event name:

_**ApplicationName**_

Parameters:

|parameter|value|
|:-------|:-----------------------|
|string | application name text |
| color | text color |

Example:

`Panel.Send(ApplicationName, "MyApplication");`<br>
`Panel.Sendf(ApplicationName, F("MyApplication"));`*<br>

For the string values the F() macro can be used in both Send() and Sendf().