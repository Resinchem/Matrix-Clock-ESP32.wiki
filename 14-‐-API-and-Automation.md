The firmware provides a number of commands that can be executed by simply sending special values to the IP address of the controller.  This allows the matrix to be used in automations by external systems like Home Assistant.  The available commands are listed here.

### API Commands
Each API command begins with the IP address of the controller followed by /api and then the command and value.  For example, to send the command turn the LED display off:

`http://192.168.182/api?system=off`

|API Command|Valid (x) Values|Comments|
|-------|------------|--------|
`?mode=x`| 0-3 | Set the mode to Time & Temp (0), Countdown (1), Scoreboard (2) or Text Display (3)
`?brightness=x `| 0 - 255 | Sets the overall brightness of the matrix
`?binaryclock=x`|on, off, toggle|Turn on/off binary mode for clock display
`?tempint=x`|-99 to 199|Push an internal or indoor temperature value to the system. No conversion occurs, so temperature should be send in the desired °F or °C.  Only valid when the indoor temperature source is set to 'Local API'.  Available with firmware version 0.25 or later.  
`?tempext=x`|-99 to 199|Push an external or outdoor temperature value to the system. No conversion occurs, so temperature should be send in the desired °F or °C.  Only valid when the outdoor temperature source is set to 'Local API'.  Available with firmware version 0.25 or later.
`?countdown=x`| start, stop, toggle, reset | Use to start, stop or toggle the running state of the countdown. Reset will stop the timer (if running) and reset the countdown timer to the default starting time. The display mode must first be set to Countdown (1) for this command to apply.
`?buzzer=x` | 1 - 5 | Remotely sound the onboard buzzer for 'x' seconds.  It is recommended to keep the duration to three or less to avoid possible watchdog issues.
`?leftscore=x`|0 - 99|Set the left (visitor) score on the scoreboard to x.
`?rightscore=x`| 0 - 99 |Set the right (home) score on the scoreboard to x.
`?texttop=x`| Any 6 characters | Set the top row of text for Text Display mode.
`?textbottom=x`| Any 6 characters | Set the bottom row of text for Text Display mode.
`?texteffect=x`| 0 - 7 | Sets the text effect.  See the section on Text Display management for a list of effects and the corresponding numeric value. Set this to 0 for no effect.
`?textspeed=x` | 1 - 10 | Set the speed or frequency of the applied text effect.  Does not apply if texteffect = 0
`?wled=x`| off, on, toggle | Toggle the WLED controller and display mode off or on,  Can use 0 (off), 1 (on) or 2 (toggle) as well
`?system=x`|off, on, toggle, reset, otaupdate| Issues command to turn the LEDs off (off), turn the LEDs on (on), toggle the LEDs (toggle), reboot the controller (reset) or put the system into Arudino OTA mode (otaupdate)

#### Return Values
Each command will return two values to the calling application:  content and status.

- _Content_: This is a simple informational string showing whether the command was successfully sent or if there was a problem with the command or its value.

- _Status_: This is an HTTP status code.  It will always be '200' if the command was accepted and sent and '400' if there was an issue or the command/value is invalid.

Example:

Command Sent:  `http://192.168.1.182/api?system=off`

![Image](https://github.com/user-attachments/assets/d37a3284-f263-441f-82bf-eb74770e32f9)

Invalid Command Sent: `http://192.168.1.182/api?brightness=300`

![Image](https://github.com/user-attachments/assets/e432c832-7ccc-4140-83f7-d7e0571e61ff)

#### Combining Multiple API Commands

You can send multiple commands in a single HTTP request.  To do so, separate each command after the first one with an ampersand (&).

Examples:

`http://192.168.1.182/api?system=on&mode=2&brightness=128`

The following command would turn the system LEDs on, change to scoreboard mode and set the LED brightness to 128.  **The commands will be executed in the order specified in the URL**.  In addition, only the response from the _first_ command will be sent back to the client.

_Special Note on Sending Text_:

As specified in the wiki sections on the Text Display mode, spaces can be inserted into the text strings to display by using the ampersand (&) symbol.  However the ampersand has special meaning in URL commands.  For this reason, if you need to insert a space into the text string values for the `texttop` or `textbottom` command, substitute a dollar sign symbol ($ - ASCII 36) for the space instead of the ampersand.

Example:
`http://192.168.1.182/api?texttop=go$to` (Inserts a space between "go" and "to).

_WLED Commands_

Obviously, using the WLED commands require that you have the secondary WLED controller installed and configured in the settings.  You can accomplish the same results by using the WLED web interface to toggle the state of WLED or by sending an appropriate power command to the WLED API.  See the [official WLED documentation](https://kno.wled.ge/interfaces/http-api/) for more info on using the WLED API instead of the matrix clock API.

### API - Get States

You can get the current states, settings and options from the **primary** (or clock) controller by issuing the following command:

`http://your-controller-ip/api/state`

This will return a JSON payload with key:value pairs representing all the current settings of the controller.  Here's an example payload:

```
{
   "power": "on",
   "displaymode": "0",
   "wled": "off",
   "binaryclock": "off",
   "brightness": "15",
   "countdown": "stopped",
   "scoreleft": "0",
   "scoreright": "0",
   "texttop": "HELLO",
   "textbottom": "WORLD",
   "texteffect": "0",
   "textspeed": "1",
   "config": {
      "devicename": "MatrixClock32",
      "maxmilliamps": "10000",
      "bootmode": "0",
      "numfont": "1",
      "autoonoff": "on",
      "autoofftime": "23:30",
      "autooffbrightness": "0",
      "autoontime": "07:00",
      "autoonbrightness": "35",
      "hoursformat": "12",
      "timezone": "EST+5EDT,M3.2.0/2,M11.1.0/2",
      "gmtoffset": "na",
      "dstoffset": "na",
      "autosync": "on",
      "ntpserver": "us.pool.ntp.org",
      "timesyncinterval": "60",
      "tempunits": "F",
      "tempdisplay": "dual",
      "inttempsource": "sensor",
      "tempcorrection": "-0.80",
      "inttempinterval": "60",
      "exttempsource": "owm",
      "owmkey": "7929********",
      "owmlat": "39.8083",
      "owmlong": "-98.5552",
      "exttempinterval": "600",
      "countmin": "1",
      "countsec": "0",
      "buzzer": "on",
      "teamleft": "&V",
      "teamright": "&H",
      "wledip": "192.168.1.238",
      "wledpresets": "3",
      "colors": {
         "time": "Blue",
         "tempint": "Red",
         "tempext": "Green",
         "countactive": "Green",
         "countpaused": "Orange",
         "countfinalmin": "Red",
         "scoreleft": "Green",
         "scoreright": "Red",
         "texttop": "Red",
         "textbottom": "Green"
      }
   }
}
```

_Note that all JSON values are **strings**_.  It is up to your external app (e.g Home Assistant) to extract the desired key:value pair from the JSON and if necessary convert it to a numeric, boolean or other appropriate type.  The potential values for each key are listed below:

**Root/base values**
|Key|Valid String Value(s)|Notes
|------|----------|-------
power| on, off | Current state of LEDs
displaymode|0, 1, 2, 3|Current display mode (0 = clock, 1=countdown, 2=scoreboard, 3=text display)
wled| on, off|Whether WLED mode is active (on)
binaryclock| on, off|Whether clock is in binary mode (on) or not (off)
brightness| 0 - 255 | Current LED brightness level
countdown|running, stopped| Current state of countdown timer
scoreleft| 0 - 99 | Current score for the left (visitor) team
scoreright| 0 - 99 | Current score for the right (home) team
texttop| 0-6 chars | Up to six characters for the current top row text
textbottom| 0-6 chars | Up to six characters for the current bottom row text
texteffect| 0 - 7 | Current text effect in use. _See text display management for effect assigned to each number_
textspeed | 1 - 10 | Speed of the current text effect

**[config] Nested Key** - these are primarily the values saved in the config file, but will return the current active value if different.
|Key|Valid String Value(s)|Notes
|---|---------------------|-----
devicename|up to 16 chars |Device name assigned during onboarding
maxmilliamps| 5000-15000 |Max milliamp limiter value set during onboarding
bootmode | 0 - 4 |Default display mode after boot.  Values correspond to [displaymode] above
numfont | 0 - 2 | Numeric font in use (0 = seven segment, 1 = modern, 2 = hybrid)
autoonoff|on / off|Whether the auto on/off feature is enabled (on) or disabled (off)
autoofftime| hh:mm | Time (in 24-hour format) when the auto-off brightness will be applied
autooffbrightness| 0 - 255|Brightness applied at the auto-off time.  Zero will turn LEDs off
autoontime|hh:mm| Time (in 24-hour format) when the auto-on brightness will be applied
autoonbrightness| 0 - 255 | Brightness applied at the auto-on time.  This should be greater than 5 to assure the LEDs turn on.
hoursformat | 12 or 24|Hours displayed in 12-hour or 24-hour format
timezone | posix string |Current time zone (see web settings for more info). Will return "custom" if offsets in use.
gmtoffset | -12 to 14 / na | GMT offset hours. Only used if no timezone.  If timezone used, this key will return "na"
dstoffset | -12 to 14 / na | Daylight savings offset hours. Only used if no timezone.  If timezone used, this key will return "na"
autosync | on, off | Whether time syncs to an NTP server
ntpserver | string | Server URL for NTP time sync.  Does not include 'http://'.  Will show 'na' if autosync is off
timesyncinterval |0, 15 - 1440 | How often, in minutes, the time is synced to the NTP Server.  Will return 0 if autosync is off.
tempunits| F or C | Indicates whether current temperature readings are shown in Fahrenheit or Celsius
tempdisplay|inside, outside or dual|Indicates which temperatures are displayed when the system is in clock mode
inttempsource|sensor or api|Returns the current source for indoor temperature, either the onboard sensor or pushed from an external system via the API.
tempcorrection| -10.00 to +10.00|Correction value applied to indoor temperature sensor.  May contain up to two decimals. Only applicable if indoor source is 'sensor'.
inttempinterval| 1 - ? | How often, in minutes, a new reading is taken from the onboard sensor and the inside temperature is updated.  Only applicable if indoor source is 'sensor'.
exttempsource|owm or api|Returns the current source for outdoor temperature, either OpenWeatherMap (owm) or pushed from an external system via the API.
owmkey| up to 12 chars | Returns a masked string (for security), showing the first 4 characters of the OpenWeatherMap API key, if used. "NA" will be returned if no key is in use. Only applicable if outside source is 'owm'.
owmlat| -90 to +90 | Returns OWM latitude used.  Will return up to four decimals if specified in the settings. Only applicable if outside source is 'owm'.
owmlong| -180 to +180 | Returns OWM longitude used.  Will return up to four decimals if specified in the settings.  Only applicable if outside source is 'owm'.
exttempinterval| 10 - ? | How often, in minutes, the outside temperature is refreshed from OpenWeatherMap (minimum of 10 minutes to prevent excess API calls). Only applicable if outside source is 'owm'.
countmin | 0 - 99 | Default starting minutes for the countdown timer
countsec | 0 - 59 | Default starting seconds for the countdown timer
buzzer | on, off | Whether the onboard buzzer is enabled and will sound when countdown expires
teamleft | Up to 3 chars | Current team name assigned to left (visitor) score
teamright | Up to 3 chars | Current team name assigned to right (home) score
wledip | IP address |IP address of the secondary WLED controller, if used.  Will return 0.0.0.0 if secondary WLED controller is not in use.
wledpresets | 0 - 20 | Number of WLED presets to include in cycle for pushbuttons.  Will be 0 if WLED controller is not in use

**[config][colors] Nested Key** - Current color values assigned to different display elements.  Each key will return a descriptive color name (e.g. Blue, Red, etc.) as seen in the color drop down selection on the main web settings page.

|Key|Valid String Value(s)|Notes
|---|---------------------|-----
time | Color name |  Color used for time display (and hours in binary mode)
tempint | Color name | Color used for indoor temperature display (and minutes in binary mode)
tempext | Color name | Color used for outdoor temperature displa (and seconds in binary mode)
countactive | Color name | Color used when countdown timer is actively running
countpaused | Color name | Color used when the countdown timer is stopped or paused
countfinalmin | Color name | Color used when the countdown timer is active and in the final minute
scoreleft | Color name | Color used for left (visitor) team name and score
scoreright | Color name | Color used for right (home) team name and score
texttop | Color name | Color used for top row text when in text display mode
textbottom | Color name | Color used for bottom row text when in text display mode

_Note: To return the current states, the controller must receive the request, interrupt the currently running code, compile all the current values, structure it all into a JSON format and then finally send the response to the client.  Depending upon the current state of the clock/controller, this process can take anywhere from a few milliseconds to a couple of full seconds.  Be aware of this potential inconsistent delay when using the API in your third-party system._

### Automation
The API commands can be used by any system on your network and provides some basic ways to include the matrix in your home automations or routines.  The only requirement is that the automation system used (e.g. Home Assistant, Smartthings, etc.) must have the ability to send a URL command to a specific IP address.   Home Assistant will be shown in the following examples, but the process would be similar with other systems.

In Home Assistant, you can use a RESTful command to send commands to the matrix API.  Currently, RESTful commands must be created in YAML.  The examples assume the IP address of the matrix clock controller is 192.168.1.182.  Naturally, you'd need to substitute the IP address of your clock controller. Syntax shown is current as of version 2024.12 of Home Assistant (later versions may require changes).

```
rest_command:
  matrix_on:
    url: http://192.168.1.182/api?system=on
  matrix_off:
    url: http://192.168.1.182/api?system=off
```
The above creates two RESTful commands that can be used as actions in automations or scripts:
```
automation:
  - alias: Matrix on with Lights
    triggers: 
      trigger: state
      entity_id: light.basement
      to: "on"
    actions:
      action: rest_command.matrix_on
```
The above automation would turn on the matrix LEDs whenever the basement lights are turned on.  A second automation could turn the LEDs off when the basement lights are turned off.

**Sending a value**

If you need to send a value (such as brightness) as part of the command, you can use a slightly different format of the RESTful command along a templated entity as one way to get the value from another device, entity or helper.

```
rest_command:
  brightness:
    url: http://192.168.1.182/api?brightness={{ states("input_number.matrix_brightness") | int}}
```

This will set the brightness level of the matrix LEDs to the value of the input_number helper in Home Assistant.  You can substitue other entities as well.  

This example uses the API to update the external temperature value on the matrix based on a temperature sensor in Home Assistant (the external temperature source must be set to 'Local API' in the settings):

```
rest_command:
  set_external_temp:
    url: http://192.168.1.182/api?exttemp={{ states("sensor.garden_temp") | int}}
```
You can then create an automation to push the temperature to the matrix anytime the value of the sensor changes in Home Assistant:

```
automation:
  - alias: Update Matrix External Temp
    triggers:
      - trigger: state
        entity_id: sensor.garden_temp
    actions:
      - action: rest_command.set_external_temp
```
By using scripts, automations, helpers and templated entities, you can create a Home Assitant dashboard to also control the basic features of the matrix diplay.

![Image](https://github.com/user-attachments/assets/8bf788c1-0db7-4e61-80b8-d2d55ef1002e)

See the /examples folder for the YAML I used to create the entities and dashboard above.  Also see the Home Assistant documentation for more information on automations, templated entities, etc.