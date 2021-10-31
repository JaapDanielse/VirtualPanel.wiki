## Credits
VirtualPanel was created by Jaap Daniëlse<br>

Functional design: Jaap Daniëlse<br>
Application design and development: Jaap, Tim and Paul Daniëlse<br>
Documentation review and electronics advice: Jan Daniëlse<br>

© 2021, J.C. Daniëlse, Published under MIT Licence<br>

## History
For the last 17 odd years I have been tinkering with microcontrollers together with my brother Jan who is a retired electronics engineer.
I have had long career in software engineering and architecture and still working as an IT architect.

During the past years we have working on a range of microcontrollerboards (Basic-stamp, C-control, Propeller, Duemillanove/Uno/Nano, Mega, Due, Leonardo, Esp8266, Esp32) and loads of experiments and projects. From quite early on we felt a need to have generic way of interfacing with experiments.
Jan built this nice hardware panel which had a display, a number of buttons, led's and a buzzer:<br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![PanelJanS](https://user-images.githubusercontent.com/21175753/139557188-df4c4179-55c5-41c5-b1b7-9f7c7dc8b7d1.jpg)<br>

A good start, but it had its problems: You lost a lot of pins and had to carry around a lot of 'driver' software for the different panel components each with their own way of control. 
Something better was needed and this came along when I got hold of Visual Basic. After som experimenting i got the serial connection right and created a makshift protocol that changes with each new implementation.<br>

![PanelHistoryS](https://user-images.githubusercontent.com/21175753/139557107-69289928-6066-44c5-88b1-b8a22438df11.jpg)<br>

