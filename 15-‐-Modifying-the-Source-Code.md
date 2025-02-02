There may be situations where you wish to make a small change to the firmware.  This might be to use a diffent GPIO pin for a peripheral, or maybe to change a maximum permissible or other default value.

Obviously if you are looking to make a major change like using a different sensor or display layout or to change overall functionality, it is assumed that you are an experienced C++ and Arduino IDE user, so these instructions are probably not needed.

But even if you are not a C++ user... or a programmer at all... you _can_ make small changes to the source code.  Complete instructions is beyond the scope of this wiki, but the following video has complete instructions on installing the Arduino IDE, configuring it for use with the ESP32 (and ESP8266), installing libraries, compiling, and using the Arduino OTA method for uploading:

[![11a_YouTubeThumb](https://github.com/user-attachments/assets/b905e6da-e78c-4ba0-ac24-d07c064b24cc)](https://youtu.be/KS5HOJat88k)
<br>
[Arduino IDE: ESP32/ESP8266 Basics for Non-Coders](https://youtu.be/KS5HOJat88k)

The source code is well documented if you just need to make some minor changes:

![Image](https://github.com/user-attachments/assets/684deded-fad8-4c94-bdcf-c539b5fea034)

Note that both the `matrix_clock32.ino` and the `html.h` files from the /src folder are required in your local build location. 

The /documents folder of this repository also contains information on how letters and numbers are defined and where they are positioned on the matrix should you wish to make any modification (or need to adapt the code for a different matrix layout/ratio).

From this point forward, it will be assumed that you've made the desired changes and successfully verified the code.  The remainder of this section will focus on uploading those changes to the controller using the Arudino OTA method.

**Putting the Controller in Arduino OTA Mode**

Before you can send the update over-the-air from the Arduino IDE to the controller, the controller must be placed in Arduino OTA mode.  This option can be found under the Controller commands section of the web settings page. _It is recommended that you stop any active races (timer stopped) before using the OTA method._

![11d_SettingsCommands](https://github.com/user-attachments/assets/01f03b4a-141b-4084-81b7-a10bfc976cae)

As soon as you click the Arduino OTA button and the system responds, the display will show 'Upload' and begin listening for the new code to be sent.

![Image](https://github.com/user-attachments/assets/95576d10-8a1a-408d-856d-7085e4991e02)

  The web page will also tell you that you should start the upload from the Arduino IDE.

![Image](https://github.com/user-attachments/assets/4a6d79b1-0e43-4e29-901b-8034e3a939f5)

**IMPORTANT**: The controller will only remain in OTA update mode for approximately 20 seconds.  

If it does not begin to receive an update within this time, it will exit OTA mode and return to normal operation, displaying the prior display mode.  Depending on the speed of your computer and other factors, it might take longer than 20 seconds for the Arduino IDE to compile your code and begin transmitting.  

If you find that the controller is exiting the OTA mode before the Arduino IDE starts sending the code, then the solution is to first start the upload/compile process on the IDE and watch the progress bar.

![11f_ArduinoCompileProgress](https://github.com/user-attachments/assets/c46e0a78-c172-4161-b07e-4223e43325d1)

When the progress bar reaches approximately 50-75% complete, _then_ click the Arduino OTA button on the web settings page.  The IDE should complete and begin sending the updated code before the controller exits OTA mode.  Again, this is somewhat dependent upon the speed of the computer, whether the code has been compiled previously, etc.  After a couple of attempts, you will soon get a feel for when you should launch the OTA mode from the web settings page.

After the upload completes, the controller will reboot and execute your new code.  If something doesn't work correctly, you can always reflash the original firmware using any of the firmware update methods described under the Firmware upgrade section of this wiki.

_**PLEASE DO NOT REQUEST CODE CHANGES OR FEATURE ENHANCEMENTS VIA THE ISSUES SECTION OF THIS REPO!**_

As mentioned, this project was created for a very special purpose and provide here as a source for your own projects.  If you have a change or enhancement you'd like to have considered, please use the [Discussions](https://github.com/Resinchem/Matrix-Clock-ESP32/discussions) section.