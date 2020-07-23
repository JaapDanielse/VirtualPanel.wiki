# Creating a panel for your experiment

**Quick Reference Guide** (4 pages with the most important data)
[VirtualPanel_QuickReference_V1.1.pdf](https://github.com/JaapDanielse/VirtualPanel/files/4842937/VirtualPanel_QuickReference_V1.1.pdf)<br>
**Panel Layout Forms** (to help you design a layout for your panel)
[PanelLayoutForms.pdf](https://github.com/JaapDanielse/VirtualPanel/files/3169472/PanelLayoutForms.pdf)<br>

## Getting started
The first thing is, of course, setting up the library in your Arduino environment.
Download the release zip from GitHub and copy the VirtualPanel and ArduinoPort folders into your (My)Documents/Arduino/libraries folder.<br>
From the same zip copy the VirtualPanelExe folder and copy it to a convenient place. (I always choose the (My)Documents/Arduino folder. Then create to shortcut so it can be easily used.

You will find a number of examples in the Arduino/libraries/VirtualPanel/examples. 
Load the first example (A-Button) See: Documentation page on this, load it into your Arduino and start the panel application. You will find this in the VirtualPanel folder named VirtualPanel.exe and ArduinoPort.dll (together the windows application) in the VirtualPanel folder.<br>
You can start this directly from there or setup a shortcut on a convenient place like your desktop.
If all goes well the panel will connect to the Arduino which will setup it's layout.<br>

## Programming
The main idea of VirtualPanel is to keep things as simple as possible but at the same time create many possibilities.
There are basically two functions supported by the library: Send data to the panel and receive data from the panel.<br>
<br>
**Include and Init**<br>
Put an `#include "VirtualPanel.h"` statement in top of the source of your program to include the library into your program.
Now you need to initialize the library port object by adding `Panel.begin();` in the `Setup()` section.<br>
The connection with the port uses the underlying ArduinoPort library. For use with virtual panel this is initialized on 115200 baud on serial port 0 (the one connected to USB).<br>
<br>
**Channels**<br>
To tell the panel what to do a set of channels to each of the controls is provided. You will find a page for each channel and a specification of the data you can send over the channel.<br>
Each Panel has its own set of (reserved) channels. In the pages describing each panel you will find a list. The channels are also listed in the wiki sidebar.<br>
<br>
**Sending data to the panel**<br>
The function call for sending data tot the panel is Panel.send(). This function has overloads for void, bool, string, byte, int16, uint16, int32, uint32 and float. A secondary function sendf() is provided to handle (printf) formatted strings. This is convenient for Display data where often text and (multiple) variables are mixed.<br>
<br>
**Receiving data from the panel**<br>
To get data from the panel the `Panel.Receive()` function must be called regularly.Preferably from `loop()`.
The receive function will read the incoming messages, decode them and forward an event call to the `PanelCallback()` function in your Arduino code. This Callback receives the channel-Id as parameter.<br>
In most cases there is no need to check the type because there is only one possible type.
But if needed the type can be checked by  comparing the `Panel.vpr_type` variable to one of the defined type names (see: [Panel Variables](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel-Variables))<br>
In handling the event using a switch function on the event (channel) is very efficient.<br>
<br>
**Code example**<br> 
As an illustration the code needed to set a basic program using the panel as controller.<br>

```C
#include "VirtualPanel.h" // Includes VirtualPanel Lib

bool    Power = false;
int16_t Value = 0;

void setup() {
  Panel.begin(); // Initialize the panel communications
}

void loop() {
  Panel.receive(); // Handle incoming panel data (must be in the loop)

  if (Power) Value = random(1,100); else Value = 0; // My (dummy) process
  Panel.send(Display_1,Value); // Send to the panel
  delay(250);
}

void PanelCallback(vp_channel event) { // Panel callback routine
  switch (event) {
    case PanelConnected: // Event received when connected to the panel
      Panel.send(ApplicationName,"Minimal"); // Set the application name
      Panel.send(Led_1,"$OFF"); // Led 1 off
      Panel.send(Button_3,"on/off"); // Button 3 visible, text "on\noff"
      break;
    case Button_3: // Event received when button 3 is clicked
      Power = !Power; // Toggle power status
      if (Power)
        Panel.send(Led_1,"$RED"); // Set led 1 to "Red" when Power
      else
        Panel.send(Led_1,"$OFF"); // Set led 1 to "Off" (Black) when not Power
      break;
  }
}
```

Ok, it is no more than a button controlling a led and a display-line. 
It is also real small in terms of code lines (40).
You can find this program in the Examples directory of the Arduino VirtualPanel Library together 
with a whole list of other examples and showcases.<br>
The last includes a set of limited but functional instruments such as a Frequency counter, an Oscilloscope and a Logic Analyzer.<br>

### Best practices
I found that starting with the basics of whatever experiment you want to do is often easier using just the Serial Monitor.
Once you have this running adding control using the panel is straight forward.<br>
As an example this color mixer using a NeoPixel (multicolor LED).

```C
#include <Adafruit_NeoPixel.h> // NeoPixel library

#define NEOPIXPIN 14 // NeoPixels Data pin
#define NEOPIXCNT 1  // NeoPixels Pixel Count

Adafruit_NeoPixel pixels = Adafruit_NeoPixel(NEOPIXCNT, NEOPIXPIN, NEO_GRB + NEO_KHZ800);

void setup() {
  pixels.begin(); // Init NeoPixel library.
  pixels.setPixelColor(0, pixels.Color(255,0,0)); // Output. (R,G,B) So just red here.
  pixels.show(); // Show on the (Led) pixel
}

void loop() {
}
```

This is a good starting point to set up a panel and define the control you want. Everything works and 
it is apparent what kind of control is desirable and how to set this up.<br>
I made a panel with an on/off button, three sliders (R,G,B) and a display showing the values including 
an overall brightness value.<br>
See my solution below:<br>

```C
#include "VirtualPanel.h" // VirtualPanel library
#include <Adafruit_NeoPixel.h> // NeoPixel (LedRing) library

Adafruit_NeoPixel Pixels = Adafruit_NeoPixel(1, A5, NEO_GRB + NEO_KHZ800);

bool power = false;
byte red   = 0;
byte green = 0;
byte blue  = 0;

void setup() 
{ Panel.begin();
  Pixels.begin(); // Init NeoPixel library.
}

void loop() 
{ Panel.receive();
}

void PanelCallback(vp_channel event)
{
  switch (event)
  { case PanelConnected:
      Panel.send(Button_3, "on\noff"); //set button label
      Panel.send(Slider_2, "red"); // set slider labels
      Panel.send(Slider_3, "green");
      Panel.send(Slider_4, "blue");
      Panel.send(MaxSlider_2, (int16_t)255); // set slider max value
      Panel.send(MaxSlider_3, (int16_t)255);
      Panel.send(MaxSlider_4, (int16_t)255);
      Panel.send(Slider_2, red);  // set slider current value
      Panel.send(Slider_3, green);
      Panel.send(Slider_4, blue);
    break;
    case Button_3: power = !power;  break; // catch button 3 power toggle
    case Slider_2: red   = Panel.vpr_int; break; // catch slider events, copy value
    case Slider_3: green = Panel.vpr_int; break;
    case Slider_4: blue  = Panel.vpr_int; break;
  }
  Panel.sendf(Display_1, "R:%03d    G:%03d    B:%03d", red, green, blue); // send to display
  Panel.sendf(Display_2, "Brightness: %d%%", (int)((float)(red+green+blue)/7.65));

  if (power)
  { Panel.send(Led_1, "$RED"); // set led on (red)
    Pixels.setPixelColor(0, Pixels.Color(red,green,blue)); // set Pixel color
    Pixels.show(); // send to Pixel
  }
  else
  { Panel.send(Led_1, "$OFF"); // set led off
    Pixels.setPixelColor(0, Pixels.Color(0,0,0)); // Pixel off
    Pixels.show(); // send to Pixel
  }
}
```

 
To help you design a suitable panel layout you can use the Panel Layout Forms (top of this page) and sketch your
ideas with a pencil before coding.<br>

### Compiler Warnings
When compiling I set the warning level to "All" (IDE File > Preferences > Compiler warnings).
This will alert you to things that are not really correct and might cause errors that are hard to track.
The VirtualPannel and ArduinoPort library code was constructed to build without warnings.

The examples however will result in a set of warnings indicating the switch used in PanelCallback() does not contain all enumerator values.
I chose to use this construction because it allows to omit channels you are not using resulting in more clear and compact code.<br>

For the AVR processors you can suppress this warning type by adding the `-Wno-switch` to the `compiler.warning_flags.all` property in 
C:\Program Files (x86)\Arduino\hardware\arduino\avr\platform.txt<br>
Resulting in : `compiler.warning_flags.all=-Wall -Wextra -Wno-switch`<br>
Other processor types have their own platform.txt files but use the same flag:<br>
ESP8266: `C:\Users\...\AppData\Local\Arduino15\packages\esp8266\hardware\esp8266\2.7.1\platform.txt`<br>
ESP32: `C:\Users\...\AppData\Local\Arduino15\packages\esp32\hardware\esp32\1.0.4\platform.txt`<br>
SAM (Arduino Due): `C:\Users\...\AppData\Local\Arduino15\packages\arduino\hardware\sam\1.6.12\platform.txt`<br>
MEGA2560: `C:\Users\...\AppData\Local\Arduino15\packages\arduino\hardware\megaavr\1.8.6\platform.txt`<br>


### See also:

* [Application Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Application-Controls)
* [Main Panel Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Main-Panel-Controls)
* [Monitor Panel Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Monitor-Panel-Controls)
* [Graph Panel Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Graph-Panel-Controls)
* [Info-Panel-Controls](https://github.com/JaapDanielse/VirtualPanel/wiki/Info-Panel-Controls)
* [Message Panel](https://github.com/JaapDanielse/VirtualPanel/wiki/Message-Panel-Controls)
* [Panel.begin()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.begin()-Function)
* [Panel.receive()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.receive()-Function)
* [Panel.send()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.send()-Function)
* [Panel.sendf()](https://github.com/JaapDanielse/VirtualPanel/wiki/Panel.sendf()-Function)
* [PanelCallback()](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelCallback()-Function)


