# Creating a panel for your experiment

**Quick Reference Guide** (4 pages with the most important data)
[VirtualPanel_QuickReference.pdf](https://github.com/JaapDanielse/VirtualPanel/files/3169469/VirtualPanel_QuickReference.pdf)<br>
**Panel Layout Forms** (to help you design a layout for your panel)
[PanelLayoutForms.pdf](https://github.com/JaapDanielse/VirtualPanel/files/3169472/PanelLayoutForms.pdf)<br>

## Getting started
The first thing is, of course, setting up the library in your Arduino environment.
Download the library for GitHub, Unzip and copy the VirtualPanel folder to your Arduino/libraries folder and restart 
your Arduino IDE (if needed).<br>
You will find a number of examples in the Arduino/libraries/VirtualPanel/examples. 
Load the first example (A-Button) See: Documentation page on this, load it in your arduino and start the panel application. You will find this in the VirtualPanel folder named VirtualPanel.exe and ArduinoPort.dll (together the windows application) in the VirtualPanel folder.<br>
You can start this directly from there or setup a shortcut on a convenient place like your desktop.
If all goes well the panel will connect to the Arduino which will setup it's layout.<br>

## Programming
The main idea of VirtualPanel is to keep things as simple as possible but at the same time create many possibilities.
There are basically two functions supported by the library: Get data to the panel and receive data from the panel.<br>
<br>
**Include and Init**<br>
The first thing is, of course to copy the VirtualPanel library in the Arduino\libraries directory.
Then put #include "VirtualPanel.h" in the source of your program and Panel.Init(); in the Setup() section.<br>
<br>
**Channels**<br>
To tell the panel what to do a set of channels to each of the controls is provided. You will find a page for each channel and a specification of the data you can send over the channel.<br>
Each Panel has its own set of (reserved) channels. In the pages describing each panel you will find a list. The channels are also listed in the wiki sidebar.<br>
<br>
**Sending data to the panel**<br>
The function call for sending data tot the panel is Panel.Send(). This function has overloads for void, bool, string, byte, int16, uint16, int32, uint32 and float. A secondary function Sendf() is provided to handle (printf) formatted strings. This is convenient for Display data where often text and (multiple) variables are mixed.<br>
<br>
**Receiving data from the panel**<br>
To get data from the panel the Panel.Receive() function must be called regularly.Preferably from loop().
The receive function will read the incoming messages, decode them and forward a event call to the PanelCallback() function in your Arduino code. This Callback has two parameters, the channel-Id and the data type transferred.<br>
In most cases there is no need to check the type because only one or at least a known type is transferred.<br>
In handling the event using a switch function on the event (channel) is very efficient.<br>
<br>
**Code example**<br> 
As an illustration the code needed to set a basic program using the panel as controller.<br>

```C
#include "VirtualPanel.h" // Includes VirtualPanel Lib

bool    Power = false;
int16_t Value = 0;

void setup() {
  Panel.Init(); // Initialize the panel communications
}

void loop() {
  Panel.Receive(); // Handle incoming panel data (must be in the loop)

  if (Power) Value = random(1,100); else Value = 0; // My (dummy) process
  Panel.Send(Display_1,Value); // Send to the panel
  delay(250);
}

void PanelCallback(int event, int type) { // Panel callback routine
  switch (event) {
    case PanelConnected: // Event received when connected to the panel
      Panel.Send(ApplicationName,"Minimal"); // Set the application name
      Panel.Send(Led_1,"$OFF"); // Led 1 off
      Panel.Send(Button_3,"on/off"); // Button 3 visible, text "on\noff"
      break;
    case Button_3: // Event received when button 3 is clicked
      Power = !Power; // Toggle power status
      if (Power)
        Panel.Send(Led_1,"$RED"); // Set led 1 to "Red" when Power
      else
        Panel.Send(Led_1,"$OFF"); // Set led 1 to "Off" (Black) when not Power
      break;
  }
}
```

Ok, it is no more than a button controlling a led and a display-line. 
It is also real small in terms of code lines (40).
You can find this program in the Examples directory of the Arduino VirtualPanel Library together 
with a whole list of other examples and showcases.<br>
The last includes a set of limited but functional instruments such as a Frequency counter, an Oscilloscope and a Logic Analyzer.
The panel library has been tested on UNO, NANO, MEGA, MEGA2560, DUE, ESP8266 and ESP32.

### See also:

* [Main Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel)
* [Graph Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel)
* [Monitor Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Monitor-Panel)
* [Message Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Message-Panel)
* [Info-Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Info-Panel)
