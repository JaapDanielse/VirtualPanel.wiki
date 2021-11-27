### Panel1Remote

_VirtualPanel\Examples\R-ArduinoPort-Relay_<br>

Demonstrates use of the underlying ArduinoPort library to communicate between Arduino's<br>
There are three sketches one for a 2-Arduino setup (Panel<->Remote) and one for a 3-Arduino setup (Panel<->2 remotes)
and last a Remote sketch which can be used for both setups.
The sketches use the SoftwareSerial (Arduino core)library.<br>
An application of this is using an opto coupler in the serial connection and creating galvanic isolation while still being able to control using the panel.

The Panel1Remote.ino used pin D10(RX)  and 11(TX) to communicate with the Remote.ino also on D10(RX) and D11(TX).<br>

|Panel1Remote|Connects to|Remote    |
|---:|:----------------:|:---|
|D10 (RX)|<->| D11 (TX) |
|D11 (TX)|<->| D10 (RX) |

![ArduinoPort1Relay](https://user-images.githubusercontent.com/21175753/60383490-c6467900-9a71-11e9-9046-909b3f4492d5.png)
_If connected to the same computer you can omit the ground lead._

### Panel2Remote
The Panel2Remote does the same thing but with two Remotes. On the Panel2Remote D08(RX) and D09(TX) are also used.<br>

|Panel2Remote|Connects to|Remote (1)|
|---:|:----------------:|:---|
|D08 (RX)|<->| D11 (TX) |
|D09 (TX)|<->| D10 (RX) |
|        | | **Remote (2)** |
|D10 (RX)|<->| D11 (TX) |
|D11 (TX)|<->| D10 (RX) |

![ArduinoPort2Relay](https://user-images.githubusercontent.com/21175753/60383549-892eb680-9a72-11e9-8d49-d6054710cd4b.png)
_If connected to the same computer you can omit the ground lead._

### Remote
Sketch for both remote (slave) Arduino's in this example set is Remote.ino.

