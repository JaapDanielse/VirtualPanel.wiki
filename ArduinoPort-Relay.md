### Panel1Remote
Demonstrates use of the underlying ArduinoPort library to communicate between Arduino's<br>
There are three sketches one for a 2-Arduino setup (Panel<->Remote) and one for a 3-Arduino setup (Panel<->2 remotes)
and last a Remote sketch which can be used for both setups.
The sketches use the SoftwareSerial (Arduino core)library.<br>

The Pane1Remote.ino used pin D10(RX)  and 11(TX) to communicate with the Remote.ino also on D10(RX) and D11(TX).<br>


|Panel1Remote|Connects to|Remote    |
|---:|:----------------:|:---|
|D10 (RX)|<->| D11 (TX) |
|D11 (TX)|<->| D10 (RX) |


### Pane2lRemote
The Panel2Remote does the same thing but with two Remotes. On the Panel2Remote D08(RX) and D09(TX) are also used.<br>

|Panel2Remote|Connects to|Remote (1)|
|---:|:----------------:|:---|
|D08 (RX)|<->| D11 (TX) |
|D09 (TX)|<->| D10 (RX) |
|        | | **Remote (2)** |
|D10 (RX)|<->| D11 (TX) |
|D11 (TX)|<->| D10 (RX) |

### Remote
Sketch for all remote (slave) Arduino's in this example set.

