## Matrix Clock Wiki

This is a substantial upgrade to the [original matrix clock project](https://github.com/Resinchem/LED-Matrix-Clock_WS2812b) that required Home Assistant/MQTT for management.  This version is standalone and has its own web interface for managing all settings and features.<br>

**_Note: This firmware is specifically designed to work with WS2812b LEDs in a 25x16 matrix layout.  Use of other LEDs or matrix dimensions WILL require substantial modifications to the firmware, which will not be included in this repository._**


![Clock_Modes](https://github.com/user-attachments/assets/6b27a0e8-029c-46b6-83a6-97a6dd2dc785)

PLUS OPTIONAL WLED WITH AUTO-SWITCHING!!!

![WLED_mode](https://github.com/user-attachments/assets/c1ad0f20-7490-47cc-bd92-e9091feccbf7)

Some key features of the project:
- Completely customizable via web app, including colors, layout, mode switching, etc.
- Optional time-syncing to NTP server
- Time display in 12-hour, 24-hour or binary clock modes
- Display indoor temperature, outdoor temperature or both in either °F or °C
- Customizable team names for scoreboard mode
- Multiple text effects (flash, fade-in, rainbow, etc.)
- Responsive app so settings can be accessed from desktop browser, tablet or phone
- API for optional integration/automations via third party system (e.g. Home Assistant)
- The standard build also includes the following:
    - Onboard temperature sensor for indoor temp (with correction value)
    - Three push buttons for common controls (mode, advance scores, start/stop time, etc.)
    - Rotary encoder for brightness and on/off setting
    - Buzzer for countdown timer or other use (can be toggled off)
    - Relay for auto-switching between clock and optional WLED controller

This wiki _**only**_ deals with the firmware, including installation, configuration and use of the various settings and options.  It is written much like a user guide for the firmware.  For first time installations, it is recommended that you follow the wiki articles in order at least through the first six sections (thru section "06 - Using the Web Settings").

For build details, including parts list, wiring diagrams and assembly of the matrix, please see the following:

YouTube Video: [ESP32 LED Matrix: Multi-Function with FULL WLED and more!](https://youtu.be/nE2EDA_VE_Y)

Written Guide: [An ESP32 LED Matrix Clock, Scoreboard, Timer and more with FULL WLED](https://resinchemtech.blogspot.com/2025/01/matrix32.html)





