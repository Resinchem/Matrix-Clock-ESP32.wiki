If the project was built as shown, then there are basic hardware controls that allow you to controls some features directly without the web app or API.  At times, this may be more convenient than using the web interface and management pages.

The functions of these controls vary depending upon whether the active controller is the primary clock controller or the secondary WLED controller.  Both modes are shown below.

#### Primary/Clock Controller

![11a_HardwarePhoto](https://github.com/user-attachments/assets/06a52e93-c479-440a-b33a-db6868ea9a38)

When the primary (clock) controller is active, the default functions for these controls are as follows:

_Rotary Knob Rotate_

This will increase or decrease the brightness of the LEDs.  Each step or indent of the rotary knob will change the brightness by a value of 15 (recall brightness level goes from 0 to 255). If the brightness level falls below 5, it is the equivalent of turning the LEDs off (brightness level = 0).  This is an alternate way to turn off the LEDs.  If turned off in this manner, you must increase the brightness back to a value above 5.  Otherwise, if you turn the LEDs on in another manner (say via the web app), the LEDs will turn "on", but with a brightness level of zero... which is the same as "off".

IMPORTANT: Be sure your power supply and build can handle the current (amp) requirements to run the LEDs at a higher brightness level!

_Rotary Knob Click_

The rotary knob can also be clicked like a button.  Clicking the rotary knob is the equivalent of turning the LEDs on or off.  The difference between clicking the knob vs. turning the brightness down to <5 is that when using the click, the current brightness level is remembered.  When the LEDs are turned on via another click.. or even via the web app, they will power back on at the previous brightness level.

_Top (white) Push Button_

The top button is considered the mode button.  Each press advances the display to the next mode.

![11b_ModeCycle](https://github.com/user-attachments/assets/69fe3319-65e9-4639-9fa2-618feab66f16)

Once the last mode (text display) is shown, the next press of the button wraps around to the first display mode (time and temperature).

_Middle (green) Push Button_

This button's function differs depending upon the current display mode.

- _Countdown Mode_: Pressing the button will toggle the running state of the countdown timer.  If paused, pressing will start the countdown and if running, pressing the button will pause the countdown.

- _Scoreboard Mode_: When in scoreboard mode, each press of the middle button will increase the left (vistor) score by 1.  Each subsquent press adds another 1.

- _Other Modes_:  This button is not currently used in other modes.

_Bottom (red) Push Button_

This button's function also differs depending upon display mode.

- _Countdown Mode (paused)_: If the countdown timer is paused or otherwise not running, pressing this button will reset the countdown time to the original starting time (assuming the starting value was not zero).

- _Countdown Mode (running)_: If the countdown timer is actively counting down, pressing this button the first time will pause the time.  Pressing a second time (or pressing and holding) will reset the time back to the original staring time.

- _Scoreboard Mode_: Pressing this button will increment the right (home) score by a value of 1.  A value of 1 is added to the score with each subsequent press.

- _Other Modes_: This button is not curerntly used in other modes.

_Middle (green) Button + Bottom (red) Button_

These actions occur if you press and hold the middle and bottom buttons at the same time.  Release both buttons as soon as the action occurs. Again, the action is depended upon the current display mode.

- _Countdown Mode_: This will clear out any preset starting time and set the countdown to 00:00.  Note that if you clear any starting time, you must use the web app to specify a new starting countdown time (or reboot to load the boot defaults).

- _Scoreboard Mode_: Pressing both buttons simultaneously will reset both scores back to zero.  Unlike clearing the countdown time, after resetting the scores you can immediately use the buttons to start incrementing scores again.

**NOTES on the countdown timer**

If you need more precision and accuracy when starting/pausing the countdown timer, use of the local buttons is recommended over the web application.  The local buttons use directly wired interrupts to the running process and generally respond almost instaneously to presses that start or pause the timer.

The web application, on the other hand, has to submit a web request to the ESP32.  The ESP32 will respond to this request and start the timer when possible.  But using the web app can introduce anywhere from a few milliseconds to a few seconds lag in the request to start/pause the timer.  In many cases, this may not matter.  But if you need more responsiveness when starting/pausing the time, the push button will give a much better (and consistent) response.

#### WLED Controller Mode
When the matrix is in WLED mode and WLED is showing on the display, then the physical controls act as follows:

![Image](https://github.com/user-attachments/assets/7439d360-f270-4b79-88e0-ad8d0abff2b5)

_Rotary Knob Rotate_

This works in a nearly identical fashion as the clock mode.  Each step or indent of the rotary knob will change the brightness by a value of 10 (recall brightness level goes from 0 to 255). If the brightness level falls below 5, it is the equivalent of turning the LEDs off (brightness level = 0).  This is an alternate way to turn off WLED and return to the clock controller. Note that the actual brightness in this case is relative to the brightness/current limiter as defined in WLED.  

**IMPORTANT**: Be sure your power supply and build can handle the current (amp) requirements to run the LEDs at a higher brightness level or lower the automatic brightness limiter setting in WLED!

_Rotary Knob Click_

The rotary knob can also be clicked like a button.  Clicking the rotary knob is the equivalent of turning WLEDs mode off.  

**NOTE**: When in WLED mode, you can only turn the LEDs _OFF_ via the rotary click or by turning down the brightness to 0.  When this occurs, the matrix switches back to the clock mode.  And as described above, when in clock mode, the rotary control functions differently. WLED mode must be turned ON via the web app, WLED interface or via automation/API.  WLED mode cannot be selected/enabled via the rotary control.

**WLED Presets**

If you have defined at least one saved preset in WLED with an ID/number of '1' or multiple presets with sequential IDs/numbers beginning with '1', you can use the push buttons to move through and select these presets.  See the wiki topic Using WLED and Auto-Switching for more information on WLED presets.

_Top (white) Push Button_

Quickly tapping the top (white) button will always select the first saved preset (ID/number 1).  If you do not have at least one preset saved with an ID/number of "1", this button will do nothing.

_Middle (green) Push Button_

Tapping the middle button will select the prior preset.  If the first preset is already selected, it will "wrap around" to the last preset, as defined in the settings under WLED Max Preset Number.  If you do not have more than one saved preset in sequential order, this button will do nothing.

_Bottom (red) Push Button_

Tapping the bottom button will select the next saved preset in the list.  If the last preset is already active, it will "wrap around" to the first preset. If you do not have more than one saved preset in sequential order, this button will do nothing.

_See the wiki section on Using WLED and Auto-Switching for more info on how to setup presets in WLED to work with these buttons_.