To handle events from the panel in your own code you need to implement a local PanelCallback() function.
The name and structure void PanelCallback(int event, int type) is defined in VirtualPanel.h. <br>
The function will be called if an event is decoded by the the Panel.Receive() function.