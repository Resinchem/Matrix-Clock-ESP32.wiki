When a new version of firmware is released, you can easily install this update over-the-air (OTA) right from the web settings page.  There are alternative methods which will be briefly covered here as well, but updating via the web settings is the recommended method as, unless otherwise stated in the release notes, your current WiFi configuration and other settings will be maintained.

The top of the web settings page always shows the currently installed firmware version:

![13a_CurrentVersion](https://github.com/user-attachments/assets/222cfbfe-0976-40e4-8e49-7df6f60fb22c)

You can always check this before and after a upgrade to assure that the new version has been applied.

**Obtaining the new firmware**

Whenever a new release is issued, it will include a compiled .bin file under the release's assets.

![Image](https://github.com/user-attachments/assets/38c267ec-22de-4641-8113-a738e78486a3)

Unless you plan on modifying the source code, you only need to download and save the .bin file, usually in a format of _RobotCarTimer_vx.xx_ESP32.bin_.  You do not need any other files just to apply the firmware update, but you will need this .bin file for all methods described here.

### Review the Release Notes

Each new version will contain release notes.  Please review these carefully, especially the breaking changes if listed.  In most cases, installing a firmware update will not impact your current saved configuration file.  However, in some cases, a major update or change in the structure of the config file may require that the config file be overwritten or that you reset the controller and onboard again... in which case all of your current settings and preferences may be lost.

The release notes will detail any special steps needed or any post-install impact that may be expected.

### Updating via the Web Settings

It is recommended that all firmware updates be done using a desktop browser and not from a mobile device.  Primarily this is because the downloaded .bin firmware must be accessible from the device being used for the update.  Note that regardless of the device used, it must be on the same WiFi network as the controller.

Once you have the firmware .bin file downloaded and saved locally, open the web settings page and select the Firmware Update button under the Controller commands:

![10b_ControllerCommands](https://github.com/user-attachments/assets/90f7ef86-ddd1-44f5-87e8-7733a41b50a6)

_Note: This features is currently marked as a 'beta' feature.  It has been tested with a few different ESP32 boards, but since there are so many varieties of ESP32s, it is impossible to test them all.  The 'beta' label will likely be removed when more real-world testing is completed._

Clicking the firmware upgrade button will take you to the firmware upload page.

![Image](https://github.com/user-attachments/assets/59681023-c0b1-4e03-bb9d-6982863affe6)

The process is pretty straightforward.  Simply use the 'Choose File' button to select the desired .bin file and then click the 'Update' button to start the process.

![Image](https://github.com/user-attachments/assets/c1017f8b-73e7-4538-835b-75323c40a425)

A progress bar will show the upload process.  When complete, the bar will show 100% and at this point, the controller will automatically reboot.  Due to the reboot, the upgrade page does not automatically refresh.  Watch the matrix display for it to complete the normal boot process (see Wiki section on this boot process).  You can then use the back button to return to the main settings page.

Check the top of the page to verify that the new version was successfully installed.

![Image](https://github.com/user-attachments/assets/7bd116ca-ee6a-4a00-9307-e6a8b569b879)

If the version did not update, then the upgrade was unsuccessful and the process rolled back to the prior firmware.  You can try the firmware upgrade again, but if it continues to fail, you may need to try one of the alternate methods listed below.

### Updating via USB/Desktop App

As an alternative, or if the OTA update does not work as planned, you can always flash the new firmware by connecting the controller to a computer with a USB data cable and using a desktop utility to flash the firmware.  This is covered (and identical to) the initial installation steps covered in a separate sections of this wiki, so you can refer to that section for more details.

_Always disconnect any external power from the ESP32 (or remove from controller housing) BEFORE connecting to any USB port.  Never power the ESP32 by more than one source or you risk damaging the ESP32... and possibly even the device it is connected to via USB_.

**IMPORTANT NOTE**: When using this method, and depending upon the flashing utility, the flash (and therefore your config file) may be erased before the update occurs.  If you find that the board does not complete the boot process or no display or "Join WiFi" is shown on the matrix after the update, check to see if the _MatrixClock_AP_ hotspot is broadcasting.  If so, this is a sure sign the config file was overwritten and you will need to complete the onboarding again and then update all your settings.  This is one of the reasons why using the update process via the web settings page is recommended.

### Updating via the Arduino IDE

Firmware can also be uploaded wirelessly using the Arduino IDE, but this requires obtaining the source code, compiling and then using the ArduinoOTA mode of the controller.  You will normally use this method when making changes to the source code.  See the section on modifying the source code for more information on using this method.

**A few additional notes on upgrading**
- It's always a good idea to note your current settings before updating.  Unless noted in the release notes, your current settings should not be overwritten when using the recommended method, but it's advisable that you note your current values (like your OWM API key) in the event that you need to onboard and setup the board again.

- Some ESP32 boards require that the boot button on the board be pressed and held to put the ESP32 into flashing mode until a connection is established.  This is more likely when using the desktop app or Arduino IDE methods. but if an update fails due to the inability to establish a connection with the COM port, try holding down the BOOT button in the ESP32 until the connection is made and the update starts.

- If a flash appears to fail, try it again.  Occasionally, especially when using OTA methods, it is possible that the flash was incomplete or corrupted.  If the firmware worked previously on the same ESP32, it should work with the new version.  On rare occasions, I've had to apply an update three or four times before it worked.

- Watch the power LED on the ESP32 (usually the red LED).  If you notice it flickering (it should remain solid), that generally means the board is stuck in a boot loop.  You may be able to try flashing OTA again, but often you will need to result to the USB/Desktop method if this occurs.

- If you continue to have issues, check out the Troubleshooting section of this wiki.
