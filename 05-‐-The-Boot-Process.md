As covered in the Onboarding section, the system will use the blue LED on the ESP32 to indicate that a successful WiFi connection was made. But once installed, it may be difficult to observe the LED indicators on the ESP32, so the matrix display will also used to show certain steps in the boot up process.  

One of the first things the controller attempts to do upon boot-up is to join the local WiFi and read the saved configuration file.  If either of these steps fail, the display will show the following:
<center>

![Image](https://github.com/user-attachments/assets/91e1425e-de7e-409a-861d-4fd8d59eedfc)
</center>

If you see this appear and remain on the display, then you need to complete the onboarding process again.  Some firmware updates may also require a resetting of the board and the same message will display after resetting the controller.  The "Join WiFi" message only appears if there is a problem with the WiFi or saved config file.  It will not show during a normal successful boot process.

The **normal** sequence that should be seen for a routine boot up (after onboarding) should be as follows:

- _Power Supplied_: Red LED on ESP32 should illuminate

- _WiFi Connected_: Blue LED on the ESP32 should illuminate.

- _IP Address_: If connected to WiFi, the display will briefly show the last two octets of the assigned IP address:
<center>

![04d_Matrix_IP](https://github.com/user-attachments/assets/ffc82b68-d1f7-45d5-9f73-cdc4b6e4c93e)

Example IP address: 192.168.1.182
</center>

- _OTA Updates Enabled_: The matrix will briefly display “Upload”.  This is not an indication that an upload is occurring or that the system is ready to accept an upload.  It is only used to show that OTA updates are enabled and will only display for a few seconds.
<center>

![05b_Upload](https://github.com/user-attachments/assets/2d24b8ae-2711-4729-bdcf-7dd329a81587)
</center>

- _Boot Complete_: The matrix display may go dark for a few seconds after the upload display as the initialization and startup completes.  If the boot succeeds, then matrix will launch into the selected startup mode (time and temperature by default):
<center>

![Image](https://github.com/user-attachments/assets/5b6edc6c-8832-4724-8187-5c95a3efb380)

</center>

You can use these indicators to determine if, and where, any boot problems may be occurring.  Once you see specified default starting mode displayed, the system is “live” and functioning.

_Note: If the LEDs immediately switch off after the upload message but never turn back on, assure that you have not saved the default settings with the LED brightness of less than 5 or with the LEDs in the "off" state.  See the Troubleshooting and FAQ section for additional steps if the LEDs do not turn on or you experience other boot issues._
