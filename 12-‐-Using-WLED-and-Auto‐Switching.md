![12a_wled_logo](https://github.com/user-attachments/assets/ac55213e-a4cf-401c-aafb-2f823a51d17c)

The build of the original project includes a secondary controller running WLED. Adding WLED greatly expands the features and use of the LED matrix, but this is **entirely optional**. If you do not wish to include the secondary WLED controller, simply specify (or leave) the IP address for the WLED controller in the main settings to 0.0.0.0.  This effectively disables the interface to the secondary controller while permitting all other functionality of the primary clock controller.

#### Auto-Switching

Switching output between the two controllers and the LEDs is handled via a relay.

![12b_RelaySwitching](https://github.com/user-attachments/assets/973830d1-eafd-4028-8b7e-1a568eb3ef48)

This is **NOT** a complete wiring diagram, but only shows the LED data line .switching.  Please refer to the related [YouTube video](https://youtu.be/nE2EDA_VE_Y) and written [blog article](https://resinchemtech.blogspot.com/2025/01/matrix32.html) for full build and wiring details.

Luckily, WLED has an integration for using relays and it can be configured to switch the relay to the WLED output when WLED is on and then switch it back to the primary clock controller when WLED is off.  But this does take some extra configuration of the WLED controller.

_**Note**_: You may hear an audible clicking sound from the matrix when switching between the controllers. This is normal. The sound is simply the relay physically switching off and on.

#### WLED Configuration

Complete installation and the basic configuration of WLED is well beyond the scope of this wiki, but there is ample information available online and on the [official WLED website](https://kno.wled.ge/). This section will only cover the specific configuration needed for this project.  Also note that WLED routinely releases new versions so some of the screen shots shown here may vary based on WLED version.  The info here is based on WLED version 0.15.0.

_Specify Type and Number of LEDs_

These options can be found under the Config -> LED Preference menu within the WLED app.

![12c_WLED_LEDs](https://github.com/user-attachments/assets/00c89d1e-f27d-4a57-a9f3-1d91947e8c39)

Your setup should match the above.  The matrix has a total of 400 WS2812b LEDs.  The only option you may need to change is the Data GPIO pin if you used a different GPIO pin for the LED data line.

_Define Relay and set Power On Options_

A bit further down on the same LED Preferences page, you will find additional hardware options.

![12d_WLED_Relay](https://github.com/user-attachments/assets/06856f2a-340a-4d6c-add0-02c004a2ae0c)

If you have not connected any buttons or IR receiver to your WLED controller, all of these options should be set to 'unused' and 'disabled'.  However, you will also see a section for a relay... and this does need to be defined.  Specify the GPIO pin to be used for relay control (this is _NOT_ the LED data line, but a separate line just for controlling the relay).  If built as shown, the LED data line from the WLED controller will be connected to the normally-open (NO) terminal of the relay and the clock controller will be connected to the normally-closed (NC).  If you need to reverse this wiring or if the system operates backward from what is expected, check the Invert box.

You should also clear the checkbox to turn the LEDs on after power up/reset.  Otherwise, each time the system is powered on, WLED will turn on the LEDs and in turn trigger the relay.  There is code in the primary clock controller to shut off WLED on boot if this does happen (WLED does not always seem to honor this setting), but turning off this option means that WLED will not automatically trip the relay and then have the primary controller tell WLED to turn off, which toggles the relay again.

_Define the 2D Matrix Layout_

Next, you must tell WLED that you are using a matrix and specify how that matrix is laid out.  This can be found under the 2D Configuration page of the config.

![12e_WLED_Matrix](https://github.com/user-attachments/assets/57cdf00a-5d71-40fc-b19a-48ce1317f8d2)

If you built the system as specified, then your matrix definition should match the above.

- _First LED_: This indicates where the first pixel, or where the incoming data line is connected.  For this build, that is located in the lower left corner when looking at the matrix from the front.

- _Orientation_: The orientation of the matrix is horizontal.

- _Serpentine_: This specifies how the LED strips are wired to each other.  In this case, the data signal travels to one end, then connects to the above strip on the same end, back and forth in a serpentine pattern.  So the box should be checked.

- _Dimensions_: Here you specify the number of LEDs in each row (W) by the total number of rows (H).  This build has 25 LEDs horizontally in each row and 16 total rows.  The W x H must also equal the total number of LEDs as specified under the LED preferences (400 in this case).

Be sure to save the changes on each configuration page before leaving.  

#### Other WLED Settings

_Microphone Settings_

If you added a digital I2S microphone as shown in the build, then this also needs to be configured.  This can be found under Config -> User Mods (sound reactivity was just included in the baseline WLED with the 0.15 release, so for now the setup is still found under User Mods.  This will likely change with later versions so you may need to locate the microphone settings under a different menu item).

![12f_WLED_Audio](https://github.com/user-attachments/assets/7e52d037-14a6-4169-987d-70df70cb0d75)

If built the same, then your settings should match the above.  Of course change the GPIO pins if you used different ones.  After saving your configuration, you may need to reboot the WLED controller before the microphone is recognized and sound-reactivity is enabled.

While not directly related to use for this project, there are a couple of other WLED settings you should consider reviewing.

_Automatic Brightness Limiter_

This is a safety feature and can once again be found under the LED preference menu.

![12e_WLED_Limiter](https://github.com/user-attachments/assets/c09e8db8-be4d-45cb-a3c5-2d308a6fc068)

By enabling the automatic brightness limiter and specifying a power supply size, WLED will attempt to limit the brightness to keep the total current draw of the LEDs under the max power supply current.  It is strongly recommended that you set the max current to no more than about 80% of the peak rated maximum for your power supply.

For example, if you are using a 5V 30A power supply, consider setting the max current to 24,000 mA or less.  Even at this value, you'll be surprised how bright 400 LEDs can get.  I generally set this value to around 50-60% of the max peak rating and the LEDs are still VERY bright at higher brightness levels.  You'd probably only need the LEDs to be brighter if installed in direct sunlight or other brightly lit environments.

#### WLED Presets

If you define saved presets in WLED, you can use the local pushbuttons to select and/or move through your presets.  To work properly, there are some caveats in how you define your presets in WLED.  This is not meant to fully describe how to create WLED presets (which are also used for things like playlists and macros), so please refer to the official [WLED documentation](https://kno.wled.ge/features/presets/) for more info on presets.

But each preset is given a unique ID number.  By default, when creating a new preset, the next lowest number is used, but you can manually assign an ID when creating the preset.  

![Image](https://github.com/user-attachments/assets/702c8d97-06dc-41eb-9ee2-8eecbc9742a1)

The current version of WLED (v0.15.0) permits up to a total of 250 saved presets, playlists and macros.  To have the ability to use the pushbuttons on the matrix to cycle through your presets, those presets must be in sequential order beginning with "1". If you define playlists or macros, manually give them ID numbers outside of your preset range.  For example, I generally start my playlists ID's in the 100-199 range and macros in the 200-250 range, reserving the IDs 1-99 for presets.

But what if you have a long list of presets, but only want the buttons on the matrix to cycle through a subset of these presets and not all of them.

![Image](https://github.com/user-attachments/assets/5273b91f-5da4-4d50-bb2f-c151e9b3763f)

Say that I have 10 presets as shown above, but only want the pushbuttons on the matrix to cycle through the first five.  This is where the WLED Max Preset setting comes into play.

![Image](https://github.com/user-attachments/assets/781fe761-bbf8-4be6-a27c-73c20352ece0)

By setting this value to "5", then the pushbuttons on the matrix will only cycle through presets 1 to 5. Regardless of the number of defined presets in WLED, the maximum number that can be cycled through via the pushbuttons are the first 20 presets.

![Image](https://github.com/user-attachments/assets/3654f2d4-0352-43ee-88b6-a87ed61f5c2f)

You can also use the Max Preset Number setting to disable or limit the physical pushbuttons:

_Max Preset Num = 0_

Set this value to zero if you are not using, nor have not defined, any presets in WLED that have an ID starting with "1".  You can also set this value to 0 to simply disable the pushbuttons altogether, regardeless of the defined presets in WLED.  If you have not configured WLED or defined any presets yet, it is recommended to initially set this value to zero and then later update it after you have defined your WLED presets.

_Max Preset Num = 1_

Setting this value to "1" will enable the top (white) button to select the preset with an ID of "1" regardless of the current effect that is active in WLED.  The other two buttons will be ignored.

_Max Preset Num > defined WLED presets_

If the Max Preset Num value is set higher then the defined number of presets in WLED (or the presets aren't in sequential order), then when attempting to advance the presets past the last valid preset number in WLED, an invalid command will be sent.  This won't cause a controller to "crash", but if the WLED interface is visible, you may see an error message appear:

![Image](https://github.com/user-attachments/assets/f23b69fd-5f76-4b51-bd14-90826cc585dd)

No error is shown on the matrix display and it continues to run the current pattern or effect.  But it also appears that the button doesn't work.  For this reason, if using the buttons to cycle through the presets, the Max Preset Num should always be equal to or less than the total number of sequential presets saved in WLED.

See the wiki sections on Local Hardware Control and Using the Web Settings for more information.

#### Additional Information

Again, this wiki is only covering the bare minimums needed to get WLED working in a dual-controller situation.  There is much, much more information on configuring and using WLED.

If you've never worked with or installed WLED, I do have a beginner video on creating a test WLED controller on a breadboard with no soldering that also includes installation and basic configuration of WLED:

[How to Quickly Build Your First LED Controller](https://youtu.be/dXLOqGa-n5A)

In addition, I have an entire playlist of LED projects, many of which utilize WLED and contain additional details on the setup and use:

[YouTube LED Playlist](https://youtube.com/playlist?list=PLqjDNeOVHOkf079FYwRLRoOHJwLijKkP3&si=iQ8IPvGVDgl9YHoc)

