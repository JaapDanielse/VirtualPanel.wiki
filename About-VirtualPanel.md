## Credits
VirtualPanel was created by Jaap Daniëlse<br>

Functional design: Jaap Daniëlse<br>
Application design and development: Jaap, Tim and Paul Daniëlse<br>
Documentation review and electronics advice: Jan Daniëlse<br>

© 2021, J.C. Daniëlse, Published under MIT License<br>

## Architecture
Like all good architecture VirtualPanel is layered. With each layer having it's own responsibility.
Moreover the layered approach allows more flexible use of the components.

![Architecture](https://user-images.githubusercontent.com/21175753/140498377-a34f6a44-1b98-4803-9598-e899ce496261.jpg)<br>

* First (bottom), the hardware connection (usb)serial which transports the data back and forth between microcontroller and pc.
* Second, the ArduinoPort message protocol (explained below) which formats a message so it can be checked and decoded on the other side.
* Third, the VirtualPanel Application on the Windows-side and VirtualPanel Library which implements controls (displays, buttons etc.) and defines the channels connected to these controls.
* Fourth, the actual application an terms of the thing you want the microcontroller to do and the way it reacts on controls and the configured panel on the Window-side.

This layering also allows to, for instance, create a specific dedicated panel overwriting the VirtualPanel layer, but still using the ArduinoPort
or use the ArduinoPort to implement communications between two microcontrollers or use a different connection layer for instance websocket.

## Protocol

### Requirements
* Little Overhead both in code as in computing time
* Readable messages (ASCII)
* Different Channels
* Transfer basic data types (void, string, bool, byte, int, uint, long, ulong, float)
* Simple setup (one callback, event per channel)
* Chanel definitions independent of use

### Implementation
* Each control has it's own channel (more if needed)
* Datatype defines functions specific for a channel or control
> * Button: string = button text, bool = visibility (on/off), void receive = button click
> * Graph: GraphDrawLine > Int16 = line point, int32 = line segment
* Special strings for color, text size, graph type etc. (e.g. "$RED")
* Protocol helper functions to pack data:
> * byte x,y > int16 point and byte x1,y1,x2,y2 > int32 line segment

### Message structure

A message is written in ascii text data using Ascii-Hex to encode values.<br>
Each message starts with two hex characters defining the channel followed by on hex character indicating the datatype.<br>
Then a variable section depending on the datatype and closed off with a CR (carriage return) character.

![Protocol](https://user-images.githubusercontent.com/21175753/139574307-2ce6c29f-1973-4174-bdec-788a0597f85a.jpg)<br>

_examples:_
|message|channel|datatype|content|
|:----|:----|:----|:----|
|010◁|channel 1|void||
|021Hello◁|channel 2|string|“Hello”|
|022FF◁|channel 2|byte|255|
|033FFF0◁|channel 3|int|-16|

## Testing
For testing I created a multi-panel sketch allowing me to test all functionality from one sketch. You can find it in the github repo under arduino\test.
(One of the buttons switches to the next panel).

![VirtualPanelTestSketch](https://user-images.githubusercontent.com/21175753/146681614-bc0bbc4f-de2d-4d42-857c-92a1c1cab40f.png)<br>

To test on I use a collection of different boards. I don't have all there is available, but I think the mainstream boards and usb-chips are covered.
I found there are quite a bit of differences that somehow must be taken care of in the code.

![ArduinoTestSet](https://user-images.githubusercontent.com/21175753/146681401-136d76b6-bf1b-4f50-8d70-33671fdcfc40.png)

In addition all examples have been tested on all boards. However the Due won't run the F-Macro examples because this is not supported. This is noted in the sketch's comments and in the example documentation.<br>
If you have additional boards and can assert the usability of VP please let me know (and if you run into problems too of course).

## History
For the last 20 odd years I have been tinkering with microcontrollers together with my brother Jan who is a retired electronics engineer.
I myself have had long career in software engineering and architecture and am still working as an IT architect.

During the past years we have been working with a range of microcontrollerboards (Basic-stamp, C-control, Propeller, Duemillanove/Uno/Nano, Mega, Due, Leonardo, Esp8266, Esp32) doing loads of experiments and projects. From quite early on we felt the need to have generic way of interfacing with experiments.
Jan built this nice hardware panel which had a display, a number of buttons, led's and a buzzer:<br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![PanelJanS](https://user-images.githubusercontent.com/21175753/139557188-df4c4179-55c5-41c5-b1b7-9f7c7dc8b7d1.jpg)<br>

In itself a good concept, but it had its problems: a lot of pins were needed to connect the panel and we had to carry around a lot of 'driver' software for the different panel components, each with their own way of control. 
Something better was needed and this came along when I got hold of Visual Basic. After some experimenting I got the serial connection right and created a makshift protocol which changed with each new implementation.<br>

![PanelHistory2S](https://user-images.githubusercontent.com/21175753/139574972-d272c672-9922-464e-a5fd-6cfa4a30d224.jpg)<br>

Doing this I learned a lot of do's and don't and features that are worth having. I also found that I used, more or less, the same general layouts over and over again. So it was not hard to envision a generic panel that could be controlled entirely from the Microcontroller. 

So I again started developing. This time in C# since a free version of MS Visual Studio had become available. I chose Windows Forms as ui component which, in hindsight, was probably not the best choice since it makes porting to other OS-es almost impossible. Not very experienced in C#, I was lucky to get some help from my two sons Tim and Paul. They too have chosen a career in IT and are both excellent C# programmers. Where there is shady code in VP it is not their doing :).

The result was the first implementation of VirtualPanel. Initially built for my own use, but having found it very useful, published to the public domain.
Since this first release a number of functions have been added to support functionality I thought useful and generic enough to add.

I use VirtualPanel almost on a daily basis and it really enables me to setup display and control over an experiment or prototype fast and easy.
I hope it helps you too!

Jaap Daniëlse
