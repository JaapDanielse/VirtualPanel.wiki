# (AVR) Frequency Counter  Example / Showcase

_VirtualPanel\Examples\Q-AVR Showcases\FrequencyCounter_<br>

The frequency Counter example uses the AVR interrupt mechanism to count frequency on the D5 pin.
Depending on the Arduino frequency's up to 4 MHz can be measured.

![FrequencyCounter](https://user-images.githubusercontent.com/21175753/58368713-005fb080-7ef1-11e9-9361-3217a99c21a0.png)

This example does not work on the Mega2560 / Mega1280 since TimerCounter input T1 is not connected to the edge.
If needed, rewrite to use T5

### Optional for low voltage signals
When connecting a Arduino Due (3.3v) experiment I found the Uno does not detect the signal.
Using the circuit below this problem can be fixed.

![FreqCounterCircuit](https://user-images.githubusercontent.com/21175753/133975455-475e6bb3-4656-4a12-9e6e-ea8a462bf916.png)