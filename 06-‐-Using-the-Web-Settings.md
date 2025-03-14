To access the web settings, simply enter the controller’s IP address in a browser on the same network and the main settings page should be displayed.  See the onboading section of the wiki if you do not know the IP address of the controller.

_**Note**_: The controller can be slow to respond at certain times (and based on browser caching) as the code has to wait for the current actions to complete before responding to other requests.  It is recommended that you stop any active timer functions when working with the settings page or performing other operations like firmware updates.  While the ESP32 can do a lot, it is a bit limited in terms of processing power, so it still may take a few seconds for the settings page to be displayed or any changes to be enacted.  Please have a little patience!

There are a **LOT** of options on the main settings page, so each individual section is described below.  In many cases, you will only set these values one time upon initial setup and only change them if something like your time zone changes.

### Informational Header

![Image](https://github.com/user-attachments/assets/ae58cbb4-50b9-4f10-9acd-13c75f650001)

The top section of the main (and many sub) pages displays some general information regarding the controller.

- _Firmware Version_: Current version of the firmware.  You can use this when applying future firmware updates to assure a successful update has occurred.
- _WiFi Network_: The current WiFi network name to which the controller is connected.
- _MAC Address_: The MAC address of the ESP32/controller.
- _IP Address_: The assigned IP address of the ESP32/controller.
- _Max Millisamps_: The maximum permissible milliamps the LEDs will be permitted to draw.

### Mode Display and Control

![06a2_ModeDisplay](https://github.com/user-attachments/assets/dcd47b5f-0db0-4905-9c42-3e39eb6b5404)

This section, which is also repeated on some other pages, allow to quickly control the display and mode of the system.

- _Power Button_: This button can be used to toggle the LED display on or off.  When toggled off the system continues to run, maintaining all settings, but the LED display will be off.  This can be used to save energy when not in use (the LEDs are the biggest power component... by far!) or if you simply don't want to light up the room during movie night.  Using the power button differs from setting the brightness to "0" as the power button maintains the last brightness setting and applies it when the LEDs are toggled back on.

- _WLED Control_: If a secondary WLED controller is installed and configured (see below), this button can be used to toggle the matrix display to the WLED controller.  The WLED web interface for the controller will also be opened in a new browser tab.  See the wiki section on 'Using WLED and Auto-Switching' for more details on using the matrix with WLED.
    - Notes:
        - If you have not yet defined the WLED controller in the settings (covered below), this button will not be present.  It will appears as soon as the WLED controller's IP address is entered and applied.
        - If WLED is on and running, the WLED button can toggle off WLED and return the display back to the matrix clock controller.  However, if WLED is powered down via the WLED interface (or via other external automation), control will still return to the matrix clock controller, but the WLED button on this settings page will not auto-update and may still show WLED as "ON" when it is actually off.  Just refresh the page to see the current setting.  

- _Display Mode_: The four large buttons simply allow you to easily change modes.  Simply click the desired mode.  The current mode is indicated by the "colored" button.  Each mode has additional settings that can be accessed via the 'Manage...' link under each corresponding button.  Management for each mode is covered in its own wiki section.

![06c_ModeSample](https://github.com/user-attachments/assets/9319a2e6-4f7f-43d1-b64e-1fb15dcc422f)

_*Clock & Temperature and Binary Clock share the same display mode.  Whether the time is shown in standard or binary format is a separate setting described below_

### Temporary vs. Saved (boot) Settings

There is an important concept to understand before making changes to the remainder of the settings and options.

![06b_BootDefaults](https://github.com/user-attachments/assets/e7c63447-cc90-420d-bd4d-ac4edefcc54f)

The controller maintains a saved configuration file that is used to apply setting to the matrix each time the controller boots or restarts.  All settings and options on this main settings and options page are stored in this configuration file.  When you make any changes, you can opt to make these changes _temporary_ or save them as the new _boot defaults_.

_Temporary_ changes will be maintained until changed or until the system is restarted or rebooted.  You apply changes temporarily by clearing the "Save all settings as new boot defaults" is **unchecked**.  You may wish to use temporary settings to rapidly make and test various settings.  This might be different colors or something like fine-tuning the temperature correction value.

If you make settings changes and wish to save them as the new defaults that will be loaded each time the system boots up, simply check the box and then click 'Update'.  The current settings will be written to the saved configuration file.  The system will then reboot and load these new settings as the defaults.

### Color Settings and Defaults

![06d_Colors](https://github.com/user-attachments/assets/b5f1a4ac-f54e-499a-a808-1947d93aecfc)

This section allows you to specify the LED color for various values shown on the matrix.  There are setting for each of the various display modes. Currently, there are  25 pre-defined colors from which to choose for each option, but custom colors can be added via a small change in the source code (see Modifying the Source Code).

The indivual settings are self-explanatory, but there are a few items for which you should be aware:
- Selecting Black (off) for any setting effectively turns the LEDs off for that setting.
- The binary clock colors are shared with the standard time and temperature colors.

![06e_TimeBinaryColors](https://github.com/user-attachments/assets/3d4787da-bae4-4565-ae5a-043800caee7e)

You can temporarily try out different color combinations by assuring the boot defaults checkbox is cleared when updating.  When you find the color combinations that you want to make the new defaults, check the box to save as defaults when updating. See section above on temporary vs. saved (boot) default settings.

### Global Settings
These settings are applied globally, regardless of display mode (where applicable).

![06f_GlobalSettings](https://github.com/user-attachments/assets/b86924ab-a743-4257-81b8-99bcdc21c07e)

- _Starting Mode_: Normally, you'd want the system to start up by displaying the standard time and temperature (or binary clock).  But if you want the system to startup in a different mode, such as scoreboard or text, you can simply select the desired mode here.  If you save the settings with the boot default box checked, the next time the system boots up, it will start with this new display mode.

- _LED Brightness_ (5-255): Specify a starting brightness for the LEDs (all modes).   Valid values are 5 - 255.  Values less than 5 are equivalent to "off" for most purposes.

- _Large Number Font_: "Large" numbers are those used to display the standard time, the countdown time and the two scores of the scoreboard.  You can select slightly different fonts to represent these numbers.

#### Auto On/Off
This can be used to automatically turn the LEDs off (or dimmed) at a given time. The LEDs can then be automatically turned back on (or brightened) at a second time.

![Image](https://github.com/user-attachments/assets/a156236c-ab8d-4c1b-bc28-0f5adbf0f011)

- _Auto On/Off_: Enable this to use the auto on/off feature.  If disabled, all other settings are ignored.

- _Auto-Off (dim) Time_: Specify the hour and minute, in 24-hour or military time, that you wish to turn off or dim the LEDs.  Either the hour or minutes must be non-zero (see notes on midnight below).

- _Off Brightness_: Enter the brightness to apply to the LEDs at the specified 'off' time.  Use '0' if you wish to turn the LEDs off.

- _Auto-On (brighten) Time_: Specify the hour and minute, in 24-hour or military time, that you wish to turn on or brighten the LEDs.  Either the hour or minutes must be non-zero (see notes on midnight below).

- _On Brightness_: Enter the brightness to apply to the LEDs at the specified 'on' time.  This value should be at least '5' or greater or the LEDs may fail to turn on.

_Special notes on midnight (00:00)_

The Auto-On and Auto-Off times must have a non-zero value for either the hours or minutes.  Setting a time to midnight (00:00) effectively disables that auto feature.  This is done so that you can enable Auto On/Off but only use one of the two times.  For example, if you want the LEDs to turn off ('auto-off') at 9:30 pm but then want them to remain off until manually turned back on (e.g. no 'auto-on'), you would set the times as follows:

- Auto-Off Time:  21:30
- Auto-On Time: 00:00 (effectively disabled)

This allows one of the on/off settings to be used while the other is disabled.  If both times are set to "00:00", it is the equivalent of disabling the on/off feature.

If you wish to use 'midnight', set the time to either 23:59 (11:59 pm) or 00:01 (12:01 am).

_Additional Notes on Auto On/Off_

- The auto-on or auto-off action only takes place during the actual minute that the on/off time occurs.  This means that saving a new on/off time will not take effect until the next occurance of that time.  For example, if the current time is 9:31 pm and you set the auto-off time to 9:30 pm, the LEDs will not immediately shut off.  They won't shut off until the clock again reads 9:30 pm (e.g. 24 hours later).

- The application won't prevent you from setting the same time for both the on and off times, but unpredictable results may occur depending on whether on or off is processed first and the time may flash or alternate between off/on during the minute of the on/off time.  Use a different time for off and on.

- When the clock or LEDs have been turned off via the auto-off feature, you can turn the clock back on by simply changing the brightness via the settings, rotary knob or API.  As long as one minute has passed from the auto-off time, the LEDs will turn on and remain on at the current setting until the next auto on/off time is reached.

- Use caution when making changes to the settings if the LEDs have been turned off via auto-off.  This is because the current brightness level will be zero.  Changing and saving the settings will save this '0' brightness level as the new active setting.  If you need to make setting changes, it is recommended to do so when the clock is not in 'auto-off' mode or first manually set a brightness level in the settings.

- If you have an automation system (like Home Assistant), you can have more precise control of automatically turning the matrix on/off (or setting a brightness) by using the API and automations.  The auto on/off feature here is primarily provided for those without a standalone automation platform.

### Clock and Time Defaults
This settings apply to the time zone and offsets for all clock/time displays.

![06g_ClockTimeSettings](https://github.com/user-attachments/assets/5689fba0-c684-48a5-ac89-c81c87fae46d)

- _Show as Binary Clock_: When checked, the time will show in "binary" mode, similar to many of the novelty binary clocks on the market.  

![06h_BinaryClock_Display](https://github.com/user-attachments/assets/471c6a4b-eca7-42d6-9210-10365649b2dd)

The above example shows the time as 11:57:59. The binary clock shares the same display mode as the standard clock & temperature and is impacted by nearly all other time settings.  There are a couple of differences however:

- Difference when showing time in binary mode:
    - When in binary mode, time is always shown in 24-hour/military format, regardless of the setting for the standard clock.
    - No temperatures are shown in binary mode.

- _Standard Hour Display_: You can opt to show the standard time in 12 or 24 hour (military) format.  When showing in 12-hour format with only a single temperature display (see below), then an AM/PM indicator is shown.  When showing dual-temperature, no AM/PM indicator is shown, regardless of the setting.

![06i_12_24_Hour](https://github.com/user-attachments/assets/94c31542-5cf2-4d2b-9616-4eaadcdea359)

#### Time Sync Settings
This feature deserves it own section to fully describe.  The time can optionally be synced to a standard network time protocol (NTP) server.  This will be used to initially determine and set the time at startup, but will also be used at an interval from one hour to one day to re-synchronize the time, as it will likely drift slightly over extended periods on its own.

![06g_ClockTimeSettings](https://github.com/user-attachments/assets/fefab32c-22dd-444b-b4a7-af292eb918d6)

**NOTES**: The option to Auto-Sync Time to NPT Server must be checked for any of the remaining options in this section to apply.  If auto-sync is disabled, the remaining fields will be disabled and/or ignored.

_This is the only section of the settings page where **you must save the settings as the boot defaults and reboot the controller** before the settings will go into effect.  You cannot 'temporarily' change these settings like the rest on this page._

Naturally, using an external NTP source requires that the clock controller can access the Internet.  You can setup and use your own local NTP server on most recent Windows and Linux machines and use those as the sync source as well.  Creation of a local NTP server is beyond the scope of this project, but how-to information can easily be found online by searching for 'Setup a local NTP server'.  

- _NTP Server_: Provide the URL to the NTP server to use.  There are many, many free-to-use servers available.  Ideally you want to pick a server near to your physical location, but using a generic pool such as 'pool.ntp.org' is _supposed_ to auto select the nearest server.  You can find a list of publically available servers at [pool.ntp.org](https://www.ntppool.org/).  This same link is available on the setup page for convenience.  Do not include 'http://' or 'https://' in the URL.  These are added in the firmware code.

- _Time Zone_: Here you specify your time zone. The time zone is entered in 'posix' format and includes information regarding daylight savings time (if applicable for a time zone).  You can visit this [Github Repo](https://github.com/nayarsystems/posix_tz_db/blob/master/zones.csv) for a list of valid Posix strings for all the various time zones. 

- _Sync Interval_: This indicates, in minutes, how often to sync the local clock time to an NTP server.  15 minutes is the minimum and is enforced by the NTP service to avoid apps from flooding the server with requests.  The maximum time is 1,440 minutes (once every 24 hours).  In most situations, syncing a couple of times a day should be often enough to keep the clock within a couple of seconds of the "true" time.  If you are really looking for accuracy, then you could sync once per hour... but this is probably overkill and the clock won't drift more than a few milliseconds in any given hour.

- _Use Custom Offsets_: NTP time is always reporting in Greenwich Mean Time (GMT) or Coordinated Universal Time (UTC).  There are some minor techincal differences but for the purposes of this project, they can be considered interchangeable.  All time zones are some offset value of GMT/UTC.  For example, Eastern Standard Time in the U.S. has a -5 hour offset from GMT.  This means New York is five hours behind London (where GMT is based).  If you specify a time zone above, this includes the necessary offsets for both standard and daylight savings time.  But if you want to manually specify an offset, you can check the box and specify those offsets here (in which case any time zone strings would be ignored).

The following two fields are disable unless BOTH the auto-sync and custom-offset boxes are checked.  To enable these fields, check both buttons and update the settings (temporarily - you do not need to save boot defaults just to enable the fields).
- _Custom Offsets_:
    - _GMT Offset Hours_: Specify the hours offset, positive or negative, from GMT.  Valid values range from -12 to +14, which covers all of the world's time zones.
    - _DST Offset_: If DST is observed, indicate the additional offset to be observed.  Note that when using the manual offset method, the time will not automatically adjust for daylight savings time.  This is one of the reasons that using a time zone string is preferred over manual offsets.

Again, remember that you must save the boot defaults and reboot the controller for any of the time sync settings to be applied.

### Temperature Defaults
These settings apply to the inside (internal) and outside (external) temperature displays.

![Image](https://github.com/user-attachments/assets/fb5cf220-447c-493e-b1c5-5af28e11b17c)

- _Temperature Units_: Temperature can be displayed in °Fahrenheit or °Celcius.  Note that the units are only shown on the matrix when operating in single temperature mode (see next setting).  When displaying dual-temperature, the unit symbol is omitted due to lack of display space.

![06k_Temperature_Units](https://github.com/user-attachments/assets/aa5c81f0-d055-436e-a704-4fac1bfee121)

- _Temperature Display_: You can opt to show a single temperature (indoor or outdoor) or both when displaying the time.  As shown above, when displaying dual-temperatures, the temperature unit of measure (F or C) and the AM/PM indicator (when showing 12-hour time) are both omitted.  When showing a single temperature, both the temperature unit and AM/PM indicator are shown.

#### Temperature Sources and Settings

By default, the system uses an onboard temperature sensor (AHT20) for measuring the indoor or internal temperature.  The outdoor temperature uses the free OpenWeatherMap service... which also requires that you obtain an API key (see below).

However, both temperatures can alternatively be populated via API calls.  This allows you to use a third party system (such as Home Assistant) to push temperatures to the system.  The external system or device simply must be able to publish its temperature to the API URL. See the API and Automation section of the wiki for more info.

_Inside or Internal Temperature_

![Image](https://github.com/user-attachments/assets/5d93a26a-ecb3-4518-9880-7d4fe830fa8b)

- _Inside Temp Source_: You can opt to use the onboard temperature sensor (AHT20 if you included it in your build) or you can push the interior temperture from an external system via the API.  Note that when using the API, the initial temperature will be 0° until a value is pushed from the external system.

The following settings only apply if using the onboard sensor.  They are simply ignored when using the API option.

- _Inside Temperature Correction_: If built as shown, an AHT20 temperature sensor is embedded it the external control box.  This sensor has high sensitivity and self-heating from the AHT20 board and/or the rotary encoder itself can impact the temperature.  Or if you install the matrix near a heat source or window, this can also impact the readings.  To compensate, you can add or remove values from the measured temperature in tenths of  a degree, from -10° to +10°.

![06L_Temperature_Sensor](https://github.com/user-attachments/assets/11bfbb74-7a0e-4d64-8082-2b7f42cfe162)

I used a known good source to calibrate my internal sensor.  I found that the sensor consistently reported a temperature about 0.7°F-0.8°F too warm.  So by entering a correction of -0.8, the reported temperature matches the true room temperature.

- _Inside Refresh Interval_: The indicates how often an internal temperature is retreived from the sensor, and how often the temperature will be update on the display.  There is a minimum update period of one minute, but in most cases a setting of once every few minutes should work in all cases except where rapid temperature changes may occur. 

_Outside or External Temperature_

![Image](https://github.com/user-attachments/assets/94f4ebd1-bad0-4c58-91b5-c983540728bb)

- _Outside Temp Source_: You can opt to use the free OpenWeatherMap service (API key required - see below) to retrieve your current local temperature or you can use the API to push the temperature from another source. Note that when using the API, the initial temperature will be 0° until a value is pushed from the external system.   

The following settings only apply if using OpenWeatherMap (OWM) as the source.  They are simply ignored when using the local API option.

- _OWM API Key_: Enter your OWM API key here.  Info on obtaining a free key is covered below.

- _OWM Latitude/Longitude_: Enter your location's latitude and longitude, rounded to a maximum of four decimal places.

_Hint_: Don't know your precise lat/long?  No problem!  Simply open up Google maps in a browser and click a spot in your street or yard.  Google maps will drop a marker and show you the latitude/longitude.

![06N_GoogleLatLong](https://github.com/user-attachments/assets/9fb289bf-4c79-4801-b210-109c1fa3e373)

- _Outside Refresh Interval_: Indicate, in minutes, how often the OpenWeatherMap API should be called to update the external temperature.  This is limited to a minimum value of 10 minutes to assure that the API limit is not exceeded.  While 1,000 per 24 hours works out to a call every 1.44 minutes, recall if you have more than one service using the API under your account, they are cumulative. A 10-minute refresh of the temperature should suffice for most situations.


#### OpenWeatherMap
The firmware uses a free external service to get the external temperature.  OpenWeatherMap was selected because it uses your latitude/longitude, elevation, nearby weather stations and machine learning to report a 'micro' forecast... or in otherwords to report temperature at or very near your location other than from the nearest airport or official news station.

While free, it does require that you register and obtain an API key (the process is very easy).  The free tier allows you to query the weather up to 1,000 in any 24-hour period, which is WAY more often than needed here.  To signup and generate an API key, visit the OpenWeatherMap web site and after logging in, go to "My API Keys":

![06M_OpenWeatherMap](https://github.com/user-attachments/assets/78150b8d-94b4-45bf-a3ed-e4867cdfd6fd)

To generate a new API key, simply give the key a meaningful name and click the Generate button.  As you can see above, I've created separate keys for Home Assistant and the matrix clock.  I could have used the same key if desired.  You can create as many keys as you like, but note that the calls from all the various keys are cumulative and count towards your daily quota limit.  Once you have your key, you are ready to setup the external temperature.  Of course using OWM for your temperature source requires that the matrix clock has an Internet connection.

- _OWM API Key_: Copy and paste the API key you generated above into the OWM API Key field on the settings page.


_**What if I don't want to create an OpenWeatherMap account?**_

If you don't want to create yet another cloud account (I get it!), or don't want your matrix clock connected to the Internet, then you have a few different options:

- Use the API with another system.  As mentioned above, if you have another source for outdoor temperature, you can push the temperature to the system via an API call.

- Don't use external temperature.  If you do not specify an OWM key, the external temperature will always report 0°, but the system won't "break".  You can use the option above to hide the external temperature and only display the internal temperature.

- Modify the source code to use a different service or even your own sensor that communicates wirelessly to the matrix clock (using MQTT for example).  You would need to clone or fork the source code and make these changes yourself.  _**I am simply unable to create an maintain versions for multiple weather services and/or local sensors**_.

### Countdown Timer Defaults
These default settings apply to the countdown timer mode of the clock.

![06O_CountdownSettings](https://github.com/user-attachments/assets/6f4278a7-968e-4a3a-a033-ec3b518e8d37)

These values are only loaded as the defaults when the controller boots or restarts.  You may change the starting time any any point via the Manage Countdown Timer page (see the separate wiki section for details).

- _Starting Countdown Time_: Enter the minutes and seconds that you wish the countdown timer to be set to when the controller first starts.  You can enter 0:00 if you do not wish any time to be 'pre-set' at boot.  A maximum time of up to 59 hours, 59 minutes can be set as the starting default.

- _Sound Buzzer at Time Expiration_: The matrix, as built, contains a buzzer.  The buzzer can sound automatically when time expires (it can also be sounded manually via the Timer Management page).  You can toggle the automatic buzzer off or on with this setting.

### Scoreboard Defaults
Like the countdown timer settings, these values are only used as the defaults when the controller first starts.  And like the countdown timer, these values can be changed ad-hoc from the Scoreboard management page (see separate Wiki Section).

![06P_ScoreboardSettings](https://github.com/user-attachments/assets/79710080-9dfd-4890-8d61-03f55935e613)

By default, the team names for the scoreboard are Visitor (V) and Home (H), but you can update these to any 3-character abbreviation.

![06P2_ScoreTeams](https://github.com/user-attachments/assets/f29571e7-4c0b-43d1-8929-5262a87b2bf9)

While you can use any alphanumeric character and a handful of symbols, each character is composed of only 15 pixels (5 x 3), so some characters are represented better than others.  Entry is not case-sensitive.  Entering "b" vs. "B" results in the same character display on the matrix.  

The ampersand symbol (&) has special meaning and can be used to insert a blank space.  You may have noticed that the default 'V' and 'H' each have an ampersand in front of the character.  In this case, it adds a space before the letter and in effect, centers that letter over the score.  See the wiki section on Text Display Management for more info on displaying text characters.

### Text Default Settings

Again, like many other sections, the values entered here are just the defaults loaded at boot time.  Additional or ad-hoc changes can be made from the Text Management page.

![06q_TextSettings](https://github.com/user-attachments/assets/428a048d-0169-4a7a-ac82-59e770270221)

- _Top and Bottom Rows_: You can enter two separate rows of up to six alphanumeric characters.  Both rows are optional.  You can display text only on the top or only on the bottom by leaving one of the text row entries blank.

![06q2_TextRows](https://github.com/user-attachments/assets/6ae8ea38-7be3-47a6-97fc-8ab2e57a48bf)

As mentioned under the scoreboard team names, entry is not case=sensitive.  Entering "H" or "h" will still show as 'H' on the display.  And like team names, you can use an ampersand (&) to insert a space to assist with alignment or to separate consecutive characters.  See the wiki section on Text Display Management for more info on displaying text.

- _Effect_:  A few basic effects are available for displaying the text.  The value selected here is just the boot default.  Again, you may change the effect from the Text Management page.  That section of the wiki also descibes the effects that are available.

- _Speed_: Some effects have speed control.  Again, the value here is just the default.  See the Text Display Management page here in the wiki for more details on effects and which ones have speed control.

### WLED Controller Settings
If a secondary WLED controller and relay are installed as shown in the original build, the display can be auto-switched between WLED and the clock controller.  To make this work, the clock controller needs to know the IP address of the WLED controller.

![Image](https://github.com/user-attachments/assets/f4e7b0f2-1e01-4988-9979-39ead7e79427)

- _IP Address_: Simply enter the IP address of the WLED controller.  If not using a secondary WLED controller in your build, just specify 0.0.0.0 for the IP address and this will disable any WLED integration from the clock controller.  See the wiki section on WLED and Auto-Switching for more details, including WLED requirements and setup info.

- _Max Preset Num_: The buttons on the matrix display can be used to select the first defined preset and to move to the next/previous preset.  Enter the max preset number you wish to include in the cycle for the button presses.  See the wiki topic on Using WLED and Auto-Switching for more info.  This field has a valid range of 0 - 20.  The push buttons will be ignored if you set this field to zero.  You should also set or leave this value at zero (the default) if you are not using a secondary WLED controller or do not have not defined any presets in WLED yet.

### Applying and Saving Default Settings
This was described earlier in this section, but it is worth noting again so this concept is fully understood.

![06b_BootDefaults](https://github.com/user-attachments/assets/e7c63447-cc90-420d-bd4d-ac4edefcc54f)

All of the settings on this page (except the time-sync options) can be tested or _temporarily_ applied by clearing the checkbox to save settings as new boot defaults.  This allows you to make rapid changes, test various settings and colors and preview different options quickly without rebooting the controller each time.

Whether saving defaults or just applying the changes temporarily, clicking the 'Update' button will immediately apply any changes made to the settings (except time-sync options).

![06s2_UpdatedPage](https://github.com/user-attachments/assets/4ac035fc-e8da-4531-8031-393004b7d8cb)

After the changes are applied, a results page will show all the current system settings.  If the changes are temporary (save boot defaults unchecked), a message will show at the bottom of the page stating this fact and you can immediately use the 'Back' button to return to the main settings and make additional changes if desired.  

If the box WAS checked to save the changes, then the message will say that the controller is rebooting.  In this case, your current settings are written and saved to the configuration file.  The controller then reboots and loads your new configuration.
Once the boot completes (see the boot process), you can then use the back button to return to the main settings page.

### Controller Commands

A few convenient controller commands are provided at the bottom of the main settings page.

![06t_Commands](https://github.com/user-attachments/assets/75357f49-74ab-4056-b9e1-6fa5931db49d)

- _Restart_: Clicking this button will immediately reboot the controller and reload all settings from the saved configuration file.  Any settings changes not saved as boot defaults will be lost.

- _RESET ALL_: This will delete all configuration information, **including WiFi settings, the device name and max milliamp value**. After this step, you must complete the initial onboarding and first time setup steps again.  If you need to change the WiFi settings, the device name or power supply size, then you must use this 'Reset All' command as these settings cannot be changed after onboarding.  Also note that any and all other settings you may have saved will also be lost as the 'factory defaults' will be used for the initial configuration. **The reset occurs IMMEDIATELY upon clicking the button without confirmation**, so use with care and be sure a full reset is what you want to do.

- _Firmware Upgrade_: This will open a new page where you can install a new release or different version of the firmware from a compiled .bin file over-the-air (OTA) without powering down or connecting the controller to a computer.  Full details on performing firmware updates can be found in its own wiki section.

- _Arduino OTA_: If you are modifying or compiling your own source code using the Arduino IDE, it is still possible to flash updates over-the-air.  For this to work, the controller has to be placed in 'OTA Update' mode.  Clicking this button will place the system in OTA Update mode so the new source code can be sent.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![06u_OTAUpload](https://github.com/user-attachments/assets/b3a210c6-65c0-4339-a905-9e1c0ebbda14)

The display will show 'UPLOAD' when in this state.  If no connection is established within approximately 20 seconds, the controller will return to normal operation.  See modifying the source code section of the wiki for more details on making code changes.