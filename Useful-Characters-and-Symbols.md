When creating panels I often found the need for special characters, either as controls (e.g. up/down arrows on buttons) or units in the displays (e.g. μV). I found I often used a wrong case (e.g. it is kHz and not KHz and s not S). So below a summery of symbols and characters I used.
Note that the way symbols are depicted in this page are not always the same in the panel. Sometimes symbols appear bigger or smaller than you might expect. If so, use [Text size](https://github.com/JaapDanielse/VirtualPanel/wiki/Text-Size) to get it right.

_example button:_<br>
```Panel.send(Button_1, "$BIG")```<br>
```Panel.send(Button_1, "☰")```<br>

_example display sendf():_<br>
```Panel.sendf(Display_1, "φ %03d°", Phase)```<br>



### International System of Units: base units and (selected) derived units
|Symbol|Unit|Quantity|
|:---------|:-----------------------|:-----------------------|
|s|second|time (T)|
|m|metre|Length (L)|
|kg|kilogram|mass (M)|
|A|Ampere|electric current (I)|
|K|Kelvin|thermondynamic temperature (Θ)|
|mol|mole|amount of substance (N)|
|cd|candela|luminous intensity (J)|
|Hz|Herz|frequency|
|V|Volt|electrical potential|
|W|Watt|power|
|F|Farad|capacitance|
|Ω|Ohm|resistance|
|°C|degree Celcius|temperature|
|lx|lux|illuminance|

### Prefixes
|symbol|name|decimal|
|:---------|:-----------------------|----------------------|
|G|giga|1 000 000 000|
|M|giga|1 000 000|
|k|kilo|1 000|
|-| | 1|
|d|deci|0.1|
|m|milli|0.001|
|μ|micro|0.000 001|
|n|nano|0.000 000 001|
|p|pico|0.000 000 000 001|

_Source: Wikipedia. for complete set see:[Wikipedia International System of Units](https://en.wikipedia.org/wiki/International_System_of_Units)_


### Applied prefixes
|Symbol|Unit|Decimal|
|:---------|:-----------------------|:-----------------------|
|s|second|1 s|
|ms|milli-second|0.001 s|
|μs|micro-second|0.000 001 s|
||||
|MHz|Mega-Herz|1 000 000 Hz|
|kHz|kilo-Herz|1 000 Hz|
|Hz|Herz|1 Hz|
|dHz|deci-Herz|0.1 Hz|
||||
|A|Ampere|1 A|
|mA|milli-Ampere|0.001 A|
|μA|micro-Ampere|0.000 001 A|
||||
|V|Volt|1 V|
|mV|milli-Volt|0.001 V|
|μV|micro-Volt|0.000 001 V|


### Miscellaneous Control symbols
|Character|Description|
|:---------|:-----------------------|
|⚫⚪|on/off|
|◀|left|
|▶|right / play|
|▲|up|
|▼|down|
|◁|left|
|▷|right|
|△|up|
|▽|down|
|■|stop|
|▮◁|to start|
|🞇◁|to marker|
|▷🞇|to marker|
|▶| media control play|
|⏸| media control pause|
|⏹| media control stop|
|⏺| media control record|
|⏮| media control skip to start|
|⏭| media control skip to end|
|⏏| media control eject|
|📈|Graph|
|≡|Menu|
|☰|Menu|
|⌥|regulator|
|🡢&#124;🡠|calibrate|
|🡩|upper threshold (use with horizontal bar and newline ┄┄\n🡩)|
|🡫|lower threshold (use with horizontal bar and newline 🡫\n┄┄)|


### Mathematical symbols
|Character|Description|
|:---------|:-----------------------|
|σ|Lc Sigma (standard deviation)|
|σ²|Lc Sigma (variance)|
|Σ|Sigma (summation)|
|∑|Sigma Large (summation)|
|Δ|Delta (difference)|
|𝑓|frequency|
|𝑇|Tau (period)|
|φ|Phi (phase)|
|°|degree|
|²|square|
|∞| infinity|

### Elextronic symbols
|Character|Description|
|:---------|:-----------------------|
|⎓|DC current|
|⏦|AC current|
|∿|Sine wave| 
|∧|triangle wave|
|⩘|sawtooth wave|
|⎍|block wave|


