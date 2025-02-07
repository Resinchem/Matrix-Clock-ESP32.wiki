This section lists some of the more common issues you might experience.  If you've read through the instructions in this wiki and the related hardware build [blog article](https://resinchemtech.blogspot.com/2025/01/matrix32.html) and are still having issues, please feel free to post a comment or ask a question in the [Discussions](https://github.com/Resinchem/Matrix-Clock-ESP32/discussions) area of this repo. 

_**Please reserve use of the Issues section of this repo for what you believe is a true bug or problem with the firmware!**_ 

Other types of questions or requests posted as an issue will likely be moved to the Discussions area.

### Initial Flashing Issues

This is often one of the most challenging steps for newcomers.  

**No new COM port appears**

If a COM port does not appear, the first thing to check is your USB cable.  Some cables are only meant for charging and will not pass data.  Assure your cable is a data cable.  Try a different cable if you have one.

Another cause may be that you do not have the proper USB to UART/Serial drivers installed.  These generally come preinstalled for most Windows 10/11 and Mac OSes, but if not, you can generally resolve the issue just by installing the driver(s).  The driver needed may vary based on the ESP32’s onboard USB chip, but CP2102 and CH340 are the most common.  Check your board’s documentation.  Here are links to the various drivers if needed (current at time of publication - not tested or vetted): 
- CP2102 Drivers:  [Windows & Mac](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)
- CH342, CH343 CH9102 Drivers:  [Windows](https://www.wch.cn/downloads/CH343SER_ZIP.html) or [Mac](https://www.wch.cn/downloads/CH34XSER_MAC_ZIP.html)
- CH340, CH341 Drivers: [Windows](https://www.wch.cn/downloads/CH341SER_ZIP.html) or [Mac](https://www.wch.cn/downloads/CH341SER_MAC_ZIP.html)

Follow your OS instructions for the process of installing the appropriate driver.  Once you have the proper driver installed for your machine and ESP32 board type, a new COM port should appear each time you plug the ESP32 into a USB port.

**Flash fails during 'Connecting...'  step**

To upload code to the ESP32, the board must be placed into flashing mode.  Most utilities will attempt to do this by sending a code to the board.  On some boards, this doesn't work.  So you need to manually put the board into flashing mode by pressing and holding down the 'BOOT' button on the ESP32 before the connection attempt begins and not releasing it until the connection is established.

![12a_ESP32BootButton](https://github.com/user-attachments/assets/9da6211f-66dd-4602-a05b-a3c9ec08d80a)

Depending on the board, you might only need to press the boot button right before the connection is made.  In other cases, you may need to hold this button down before applying power via the USB port and continue to hold it down until a connection is established from the flashing software.

### Onboarding and Initial Configuration Issues
These issues relate to the initial onboarding of the ESP32 after the firmware has first been flashed.

**Hotspot access point does not appear**

If after initially flashing the firmware, you do not see a _MatrixClock_AP_ hotspot for joining, check or try the following:
- Try restarting or power cycling the board.  Some flashing utilities may leave the board in flashing mode.  Power cycling should boot the board into regular operating mode.

- Assure you are near the ESP32.  The ESP32 does not have the power to broadcast a strong or far-reaching signal like your home router or wireless access points.  You should be within a few feet of the controller when onboarding.

- Is the blue LED on the ESP32 lit?  This indicates the board has successfully joined WiFi and therefore the hotspot will not broadcast. You can confirm this by using your router or other network software to see if you can find the board on your network.  Or if you know the IP address, you can try entering it into a browser of a device on the same WiFi network.  If the settings page is displayed, the board is on your WiFi.

- Did you flash the correct compiled .bin file?  Note that you _**cannot**_ flash the source code or .ino file directly to the ESP32.  The source code must be compiled and flashed using something like the Arduino IDE.  If using another utility, you must flash the .bin version of the firmware.

- If none of the above resolve the issue, you might try flashing the firmware again... or even trying a different flashing utility.  Some boards work better with different utilities or methods of flashing.  You can also try a different mobile device.

**ESP32 does not join WiFi after onboarding**

If you completed and submitted the onboarding page but do not see an illuminated blue LED on the ESP32, then this is an indication that the board was unable to join your WiFi.

![12b_ESP32BlueLED](https://github.com/user-attachments/assets/e5ffeadc-0aae-4aaf-8a54-95a0b395b547)

If the ESP32 is installed and the controller is properly connected to the LED matrix, then the display will also show the following if the controller is unable to join WiFi or there are any issues with the saved config file.

![Image](https://github.com/user-attachments/assets/5dea47d7-ad0e-497b-9873-e8c7d4e9691a)

If you see the above display or the blue LED on the ESP32 is not illuminated, try the follow steps:

- Check for the presence of the _MatrixClock_AP_ hotspot.  If this is broadcasting, it is a sure sign that joining WiFi failed.  Try joining the hotspot and repeating the onboarding process.  Make sure both your WiFi SSID and password are correct (these are case-sensitive) and try submitting the onboarding page again.

- Assure you do not have any firewall or other networking rules that would prevent the board from joining the network.

- Assure you have an adequate WiFi signal in the controller's location.  While the ESP32 has an integrated onboard antenna, it is only so good!  Placing the ESP32 into some sort of signal-blocking enclosure (e.g. metal) or near other strong sources of electrical inteference may prevent the board from connecting.  Try moving the controller to a different location.

- Currently the firmware cannot join corporate or enterprise WiFi networks (anything that requires more than a simply SSID and password).  You will need to find an alternate WiFi source or even create your own WiFi hotspot using a mobile device.  More info on using a mobile hotspot is covered under the onboarding section of this wiki.

- If the blue LED does not come on and you also do not see the hotspot being broadcast (or you notice the red LED occasionally flickering), this is a sign that the flash did not complete as expected.  Try reflashing and onboarding again.

### No Boot Sequence Shown on Startup
If the board has successfully joined WiFi (indicated by the blue LED on the ESP32) and you can access the web settings page, but you don't see the normal boot sequence on the matrix display as described here in the wiki, try or check the following:

- Power cycle the device.  Occasionally when power is applied, an external component (e.g. sensor, encoder, LEDs) may not initialize properly.  Complete removing and reapplying the power source will generally resolve the issue.

- Assure you have not set a brightness level of 0 in your saved config file.  When the brightness level is less than around 5, the LEDs are disable and will remain off (although the initial OTA verification may still be shown).  Try either the rotary encoder or the web page (if accessible) and try increasing the brightness.

- Check the web settings to assure you haven't disabled, set a brightness level or selected colors that might result in an "off" state of the LEDs.

- If none of the above resolve the situation, you may need to double-check your wiring and connections.  Using a different GPIO pin or connecting the wrong compoent to the wrong cable could be the cause.

### Time and Sensor Issues
These are some common issues related to the clock time or sensors.

**Time shown is incorrect**

To permit maximum flexibility, there are multiple methods that can be used to set the time for the clock display.  You can manually set the date and time or you can sync to an NTP server using a time zone string or your own custom offsets.  If the time shown is incorrect, double-check the time and clock default settings on the main web page.  If you are syncing and have entered the wrong time zone or offsets, the time will be incorrect.

_**Note**_: As described under the wiki section on using the web settings, any changes to sync settings require that you save the new settings as boot defaults and restart the controller. 

**External (outdoor) Temperature is 0° or obviously incorrect**

If you are using your own third-party system and the local API as the outdoor temperature source, the temperature will default to 0° until a new value is pushed from the external system.  This will occur when changing the temperature source in the settings or anytime the controller reboots.

If using OWM to obtain an external temperature, you must obtain and enter an OpenWeatherMap API key in the settings.  If no key, or an incorrect key is present in the configuration, then the returned temperature will always show zero.

Assure you have also entered the correct latitude/longitude for your location when using OWM.  If you enter the wrong coordinates, you will receive the temperature from that location.  If necessary, use Google maps or other online source to verify your lat/long, remembering that one or both values may be negative depending on your global location.

Occasionally, there is an issue with the OpenWeatherMap API.  When this happens, the temperature may temporarily show 0°.  Normally these issues are short-lived and it is likely that temperature will correct itself on the next update, as specified in the settings.

**Internal (indoor) Temperature is 0° F or obviously incorrect**

If using the local API option and an external third-party system as the source for the indoor temperature, the temperature will default to 0° until it receives a value via the local API. This will occur when changing the temperature source in the settings or anytime the controller reboots.

If built as shown and the indoor temperature source is set to 'Onboard Sensor', the system will use an AHT20 temperature/humidity sensor installed in the physical control box (the one with the rotary encoder and push buttons) for the indoor temperature.  Both the temperature sensor and rotary encoder require power and therefore can generate a small amount of heat.  This can impact the highly sensitive AHT20 sensor.  Or installing the matrix near a window or heating/cooling source can also impact accuracy.  However, an indoor temperature correction value can be applied via the settings.

![06L_Temperature_Sensor](https://github.com/user-attachments/assets/11bfbb74-7a0e-4d64-8082-2b7f42cfe162)

I will often used a known good source to calibrate my internal sensor.  I found that the sensor consistently reported a temperature about 0.5°F-1.0°F too warm.  So by entering a correction of -0.8, the reported temperature matches the true room temperature.  Note that by using a known, good source, the temperature can be calibrated to a different area of the room, such as the center of the space as opposed to a wall where the matrix may be mounted.

### Auto On/Off Issues
Be sure you have read the information for using Auto On/Off under 'Using the Web Settings'.  Most problems relate to the improper use of the times and/or making additional setting changes when the clock is in 'auto-off' mode.

**I set an 'off' (or 'on') time that is five minutes earlier than the current time, but the LEDs remained on (or 'off') when I applied the setting.**

The on-off times are _**only**_ executed at the start of, and during, the minute specified.  In other words, setting a on or off time is "forward-looking".  If the current time is 9:35pm and you set/save an off time of 9:30 pm, the LEDs will not turn off until 9:30 pm the following day.  This applies to the 'on' setting as well.  Any on/off times will not execute until the specified time occurs _after_ the time has been saved.

**The LEDs turned off as expected, but when I tried to turn them back on (rotary knob, web, API, etc.), they briefly turned on and then turned right back off again!**

The auto on/off feature checks and executes (repeatedly) during the actual full minute of the on or off time.  This is so other processing doesn't cause a missed on or off operation.  But this means if you attempt to turn the LEDs back on in the first minute that they were turned off (while the actual time is still the same as the off time), the auto-off feature runs again and just turns them back off!  The same is true if you attempt to turn the LEDs off during the minute that the auto-on routine is active. Wait at least one minute after any on/off operation before making manual changes.

### Rotary Encoder Issues

The rotary encoder is designed to control brightness by rotating the knob and to toggle the LEDs off/on via a click of the button.  Both of these features require interrupting the main code, which runs multiple times every few milliseconds.  Plus, the addition of debouncing code is needed so that a single click or turn does not register multiple times.  

This means that from time-to-time, turning or clicking the rotary knob may not register (this is more prevalent with clicking vs. rotating).  First, turning the knob needs to be done somewhat slowly.  Rapidly spinning the knob will very likely miss some of the changes.  Similary, adding a slight hold (~0.5 sec) to the click process may yield better results.  Often just repeating the action will register the click or turn.

### Setting and Web Settings Page Issues

**I cannot access the Web Settings Page**

If the ESP32 is successfully connected to WiFi, indicated by the solidly lit blue LED on the ESP32 or by observing the completion of the normal boot sequence, but you are not able to access the web settings page, try or check the following:

- Assure the device you are using and the controller are on the same wireless network.

- Assure you have the proper IP address for the controller.  Use your router or other network tools to verify.  If your router recognizes wireless host names, then you should see a device with the same device name you assigned during onboarding.

- Do not use https:// with the IP address or add any trailing text to the URL.  Just use the IP address.  If the controller's IP address is 192.168.1.217, then just enter this into the browser address bar:  
<center>

ht<span>tp://192.168.1.217
</center>

- You may need to show a bit of patience as it may take a few seconds for the web page to be returned.  While the ESP32 is a pretty amazing device, it it really isn't a powerhouse in terms of processing power.  Running a web server on top of the rest of the processing can result in occasional slow responses to web requests.  Responsiveness can also be impacted by caching in the local browser.  In some cases, the web page may appear to respond almost immediately but at other times may take a couple of seconds to respond.  If all else seems to be working properly, just have a bit of patience and the web page should respond.

**Settings not saved or are lost each time the controller restarts**

By default, when you make and apply settings changes on the web settings page, these changes are _temporary_.  This allows you to make numerous changes when setting up and testing the system without needing to reboot each time.  However, the settings will only remain in effect until the controller is restarted or rebooted.  To permanently save your settings across restarts, check the box to 'Save settings as new boot defaults'. 

![12c_SaveSettings](https://github.com/user-attachments/assets/b00c3ccd-5479-444c-931e-f4b16ff1ceb0)

As stated in the screen shot, the controller will save your current settings to the config file, reboot the controller and load your new settings.

It is also possible that new settings or features in a firmware update requires a rewriting/overwriting of the configuration file.  In this case, your settings may be lost or the controller may need to be onboarded again.  But this will always be noted in the release notes for that version, and the release notes will contain additional instructions for the settings/configuration file.

### I want to change the WiFi or Device Name

The WiFi settings and device name that you specify during onboarding are the only two settings that cannot be changed or updated via the web settings page.  To change the WiFi or the device name, you **must** do a full reset and onboard the controller again.

![12d_ResetAll](https://github.com/user-attachments/assets/83527282-a301-4d10-b090-f848cb60b1e9)

You can reset the board using the 'RESET ALL' button found under the controller commands on the web settings page.  This will erase the current configuration file and reboot the board.  Since the configuration file (and the WiFi info) is now missing, the board will begin broadcasting the _MatrixClock_AP_ hotspot and wait for onboarding.  Complete the steps under the Onboarding and First Time Setup section again, specifying new WiFi info and/or a new device name.

**Important note**: The reset occurs as soon as you click the button with no confirmation.  _All_ settings will be lost including items like the OWM API key, temperature corrections, LED colors, etc.  You may wish to note any current settings and restore them again after onboarding.

### Other general problems or questions

If you have a problem that isn't covered or resolved by the information in this wiki, the YouTube video or related blog article, there are a couple of additional steps to try.

**Use serial debugging**

The firmware contains numerous serial output statements that will send information about various stages of operation to a serial console.

![12e_SerialOutputCode](https://github.com/user-attachments/assets/a55bcbc7-f9d1-4a6e-8696-4528493a9e35)

Using the serial debug is a bit of a more advanced operation that requires a small modification to the source code and use of the Arudino IDE or other serial monitor to see the output.  See the Modifying the Source code topic if you've never used the Arduino IDE for a link to a video that covers the general setup.  But here are the specific steps needed for this project:

- Disconnect any external power source from the controller.  Also temporarily disconnect any LED strips, if any.  This is because we need to connect the controller to a computer via USB.  _**Never connect a controller to external power and USB at the same time!**_ Doing so may damage or destroy the ESP32.  The LEDs are disconnected because they can draw too much power for the USB port/5V pin.

- After disconnecting external power and any LED strips, connect the controller to a USB port on the computer.

- Download and load the source code (racecar_timer.ino) and open in the Arduino IDE.  You need to make one minor source code change near the top of the code:
<center>

![12f_SerialOutputOption](https://github.com/user-attachments/assets/258ef969-7259-46cf-971d-0522a0b9e591)
</center>

- By default, serial monitoring is disabled as it would just add unneeded overhead processing when the system is being used wirelessly.  To enable serial debugging set the value to 1.  Save and upload the changes to the controller.

- As soon as the firmware upload completes, open and watch the serial monitor.  If you miss the initial boot output, just reboot or power cycle the board.  Watch the serial output for messages:
<center>

![Image](https://github.com/user-attachments/assets/d0d9d3a1-48e0-4393-999f-6537d8bf9b44)
</center>
The serial output can be handy in determing where the controller or firmware stopped or returned an error based on both the message and the location of the serial statement in the source code.  This can help assist in at least locating the portion or procedure in the firmware causing an issue or failing.
<br><br>

- While techinically not required, it is recommended that you set the SERIAL_DEBUG back to 0 and upload the firmware before restoring the controller back to WiFi operation.

**Post a question or comment**

If all else fails, try posting a question or comment in the [Discussions](https://github.com/Resinchem/Matrix-Clock-ESP32/discussions) area or under the comment section of the [YouTube video](https://youtu.be/nE2EDA_VE_Y) or [blog article](https://resinchemtech.blogspot.com/2025/01/matrix32.html).  You are much more likely to receive helpful assistance if you can include as much of the following information as possible:

- Hardware used, especially if you used different hardware than specfied in the written blog article.
- Any steps you've tried and the results, output or actions observed.
- Try to be as specific as possible in the question you are asking or the problem you are seeing.
<center>

![12h_ItDoesntWork](https://github.com/user-attachments/assets/648be454-f0f9-4fc8-8805-e8e55f54a40f)
</center>

Simply saying "Help" or "It doesn't work" will likely not receive any responses.  For information on how and what to include in your request, you can read the following:

[How to Ask for Help](https://resinchemtech.blogspot.com/2024/12/ask-for-help.html)

Also do not post questions in the Issues.  Use the [Discussions](https://github.com/Resinchem/Matrix-Clock-ESP32/discussions) area instead.