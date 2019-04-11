
# Program code

## Minimal code
`#include “VirtualPanel.h”`

`void setup ()`
`{    Panel.Init();            }`

`void loop ()`
`{    Panel.Receive();    }`

`// callbackroutine`
`void PanelCalback (int event, int type)`
`{ switch (event)`
  `{  case EventName:`
      `…`
      `break;`
`}}`

Panel.Send (EventName, variable*);
Panel.Sendf (EventName, formatted string**, format variables …);
* types depending on event.
** see printf formatting
