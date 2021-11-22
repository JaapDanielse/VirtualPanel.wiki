### Panel Overview
Overview of the main panel controls. Chanel names in blue.

![PanelPictures](https://user-images.githubusercontent.com/21175753/57179897-3de99480-6e83-11e9-88d8-97790d7aadb1.png)

Channel names in blue. Numbered channels: first number in blue "to range" between brackets.<br>

### Application Name
On the panel the ApplicationName can be set to identify the Arduino application running.<br>
Next to the text the text size and color can be set.<br>
Reserved Channel: [ApplicationName](https://github.com/JaapDanielse/VirtualPanel/wiki/ApplicationName-Channel)
<br>

### Panel Color
The panel's color bars and the graph color bar can be set to distinguish between applications.<br>
Reserved Channel: [PanelColor](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelColor-Channel)
<br>

### Displays
The panel has four displays (1-4) which can be used to output a string or numeric value<br>
Displays 1 and 2 can be used over the full width of the display pane. In this case they overlap displays 3 and 4 which cover only half the pane. Next to the text the text size and color can be set.<br>
When a display is double clicked a (void) event over the Display_'x' channel is generated. This is similar to a button clicked once. On receive you can, for instance, activate an input field over this display.
Reserved Channel: [Display_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/Display_'x'-Channel)
<br>

### Buttons
There are 17 buttons. A button can be activated and deactivated. The button text, text size and color can be set.<br>
When a button is clicked a (void) event over the Button_'x' channel generated.<br>
Reserved Channel: [Button_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/Button_'x'-Channel)
<br>

### Led's
There are 13 Led's. A Led can be activated and deactivated. The Led color can be set.<br>
Reserved Channel: [Led_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/Led_'x'-Channel)
<br>

### Sliders
There are five sliders four vertical, one horizontal. The sliders overlap with groups of three buttons.<br>
A slider value start at the bottom or left with zero. The maximum value can be set. Moving the slider generates a (series of) vp_int event over the Slider channel.<br>
The sliders < > markers can be used for single value changes.<br>
Reserved Channels: [Slider_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/Slider_'x'-Channel), 
[MaxSlider_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MaxSlider_'x'-Channel)
<br>

### Inputs
The main panel has two input fields. These can be used to request user input in a number value or text form which can be typed in by the user. In [Basic Examples](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples) is the F-Input example demonstrating this. 
The inputs can handle any number type and when submitted generate an event of the same type on the PanelInput_'x' channel. 
The Label of an input can be set. A minimum and maximum value can be assigned to an input, when used with a text input
this is interpreted as the minimum and maximum string lenght.<br>
Reserved Channels: [PanelInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelInput_'x'-Channel),
[PanelInputLabel_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelInputLabel_'x'-Channel),
[MinPanelInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MinPanelInput_'x'-Channel),
[MaxPanelInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MaxPanelInput_'x'-Channel)
<br>
### See also:
[Basic Examples A](https://github.com/JaapDanielse/VirtualPanel/wiki/Basic-Examples#button-a)<br>
