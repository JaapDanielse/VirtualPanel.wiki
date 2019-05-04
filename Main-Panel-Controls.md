### Panel Overview
Overview of the main panel controls. Chanel names in blue. Nub

![PanelPictures](https://user-images.githubusercontent.com/21175753/57179897-3de99480-6e83-11e9-88d8-97790d7aadb1.png)

Channel names in blue. Numbered channels: first number in blue "to range" between brackets.<br>

### Application Name
On the panel the application name can be set to identify the Arduino application running.<br>
Next to the text the text size and color can be set.<br>
Reserved Channels: [ApplicationName](https://github.com/JaapDanielse/VirtualPanel/wiki/ApplicationName-Channel)
<br>

### Displays
The panel has four displays (1-4) which can be used to output a string or numeric value<br>
Displays 1 and 2 can be used over the full width of the display pane. In this case they overlap displays 3 and 4 which cover only half the pane. Next to the text the text size and color can be set.<br>
When a display is double clicked a (void) event over the Display_'x' channel is generated.
Reserved Channels: [Display_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/Display_'x'-Channel)
<br>

### Buttons
There are 17 buttons. A button can be activated and deactivated. The button text, text size and color can be set.<br>
When a button is clicked a (void) event over the Button_'x' channel generated.<br>
Reserved Channels: [Button_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/Button_'x'-Channel)
<br>

### Led's
There are 13 Led's. A Led can be activated and deactivated. The Led color can be set.<br>
Reserved Channels: [Led_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/Led_'x'-Channel)
<br>

### Sliders
There are five sliders four vertical, one horizontal. The sliders overlap with groups of three buttons.<br>
A slider value start at the bottom or left with zero. The maximum value can be set. Moving the slider generates a (series of) vp_int event over the Slider channel.<br>
The sliders < > markers can be used for single value changes.<br>
Reserved Channels: [Slider_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/Slider_'x'-Channel), 
[MaxSlider_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MaxSlider_'x'-Channel)
<br>

### Inputs
The main panel has two inputs. These can be used to request user input in a number value or text form.<br>
The inputs handle any number type and when submitted generate an event of the same type on the PanelInput_'x' channel.<br>
The Label of an input can be set. A minimum and maximum value can be assigned to an input, when used with a text input
this is interpreted as the minimum and maximum sting lenght.<br>
Reserved Channels: [PanelInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelInput_'x'-Channel),
[PanelInputLabel_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/PanelInputLabel_'x'-Channel),
[MinPanelInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MinPanelInput_'x'-Channel),
[MaxPanelInput_'x'](https://github.com/JaapDanielse/VirtualPanel/wiki/MaxPanelInput_'x'-Channel)
<br>

