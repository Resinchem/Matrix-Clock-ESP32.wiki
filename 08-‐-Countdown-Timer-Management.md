The Countdown Management page is accessed via the link under the Countdown Mode button.

![08a_CountManageLink](https://github.com/user-attachments/assets/bb2f5e6d-ff81-4f65-9ac5-638e8c895f68)

_Note: The display will automatically be switched to Countdown mode when clicking the 'Manage' link._

This page would normally be used to control the actual countdown process.  No values entered here are saved to the configuration file.  Therefore, any values entered will be lost when the controller is restarted.  To make permanent config changes, see the main web settings page.

![08b_CountManagePage](https://github.com/user-attachments/assets/c6dde5b6-a709-42d2-9782-07a15c7dd917)

_Starting Countdown Time_

You can set or change the starting countdown time in minutes and seconds (59 minutes, 59 seconds is the maximum).  This can be handy when repeatedly using the countdown from the same initial value.  Example use may be something like a card or board game that has a time limit.  When time expires, you can simply click the 'Set Time' button again to restore the timer back to the starting value.

_Start/Stop the Countdown_

Clicking the 'Start' button will begin the countdown.  The 'Start' button will switch to a 'Stop' button.  You can click the 'Stop' button to pause the countdown and then restart it by clicking the button again.  This can be done as often as desired prior to countdown expiration.

If you have specified different colors for an active vs. paused countdown, the LEDs will also change color to indicate if the countdown is actively running or paused.

_Sounding the Onboard Buzzer_

If you included a buzzer or horn in your build and have enabled the buzzer option in the main settings, then the buzzer will sound automatically.  However, you may manually sound the buzzer at any time by clicking the button (the buzzer will sound for approximately 2 seconds).

**Note**: Manually sounding the buzzer while a countdown is actively running may cause the countdown display to briefly 'freeze'.  Don't worry, the actual time is still being tracked.  As soon as the buzzer completes, the countdown display will refresh with the active time remaining.  This may appear as if the timer stopped and then skipped a second or two.  Internally, the time is still being accurately tracked.  For this reason, you should avoid manually sounding the buzzer in the final few seconds of a countdown.

_Alternate Countdown Control_

If built as shown, then you can also use the local pushbuttons on the display itself to start, stop and reset the countdown as well.  See the Wiki section on Local Hardware Control for details.

**NOTES on the countdown timer**

The active display mode must be set to countdown and the countdown timer must be displayed on the matrix for the timer to actively run.  If you switch to a different display mode when the countdown is active, it will automatically be paused.

If you need more precision and accuracy when starting/pausing the countdown timer, use of the local hardware buttons is recommended over the web application.  The local buttons use directly wired interrupts to the running process and generally respond almost instaneously to presses that start or pause the timer.

The web application, on the other hand, has to submit a web request to the ESP32.  The ESP32 will respond to this request and start the timer when possible.  But using the web app can introduce anywhere from a few milliseconds to a few seconds lag in the request to start/pause the timer.  In many cases, this may not matter.  But if you need more responsiveness when starting/pausing the time, the push button will give a much better (and consistent) response.

See the wiki section on Local Hardware Controls for more info on using the buttons.