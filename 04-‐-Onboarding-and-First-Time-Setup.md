## Onboarding the Controller
If the controller has never been set up or if it is reset/erased, you must onboard the controller to your WiFi and specify a few starting settings.  If you have successfully flashed the firmware, you can place the ESP32 in the controller and power up the system normally.  You can also continue to power the ESP32 via a USB cable for the onboarding process.

**_IMPORTANT_**: If you are attempting to flash the firmware via USB cable and the ESP32 is installed in the controller, **DISCONNECT ANY OTHER EXTERNAL POWER SOURCES**.  Never provide two power sources (USB and external) to the ESP32 at the same time!  This will likely damage the ESP32 and could potentially damage the computer it is connected to as well.

You will need a mobile phone or other device (e.g. tablet, laptop) that can join an ad-hoc WiFi network.  Two independent devices will be needed if you want to join the controller to a WiFi hotspot being broadcast by one of these devices.

The following examples will show an Android phone, but the process should be similar on an Android tablet or Apple iPhone/iPad.

### Joining The Controller Hotspot
You should be in the near vicinity of the controller for the onboarding process.  Power up the ESP32 with the firmware installed and open the WiFi settings on your mobile device.

![Image](https://github.com/user-attachments/assets/fc031842-c3dd-43db-8621-3d471993f4d3)

You should see a WiFi access point called “MatrixClock_AP”.  If you do not immediately see this access point (AP), wait a few minutes and make sure you are within 10’ of the controller.  Restart the controller again if the AP does not appear.

Join this AP with your device.  You may be warned that the AP does not have Internet connectivity.  If prompted, select to remain connected to this AP.

You may also be prompted to “log in” to the new WiFi.  If so, it should open your browser to the onboarding page.  If not, simply open a browser and go to the IP address:

**ht<span>tp://192.168.4.1**

![Image](https://github.com/user-attachments/assets/1fe3d4b2-18b1-4d68-8551-c34327437082)

Enter in the WiFi name (SSID) and password for your wireless network.  See the special note below if you want to join a hotspot being broadcast by this or another device.  Then enter the specific information for your installation:

_**Device Name**_: Each controller on a given network **must** have a unique name.  This identifies the device on the WiFi, is used for OTA (over-the-air) updates and is also reflected on the web settings page so you can assure you are working with the correct controller in a multi-controller situation.  You can use something like MatrixClock-01, MatrixClock-02, etc. but the device name should only use letters, numbers and the hyphen (-) and must be 16 characters or less.

_**Max Milliamps**_: To prevent the LEDs from attempting to draw too much current for your power supply (and wiring), specify a maximum value.  As a general rule, you should specify no more than 80% of the peak current rating for the power supply in use. For example, if you are using a power supply rated for 5V 20A, then you would set the max milliamps to 16,000 or less (20A x 0.8 = 16A x 1000 = 16,000 mA).  The lower the value, the less the maximum brightness of LEDs, but even at 10A (10,000 mA), the LEDs will be very bright.  Also assure that any wiring, connectors, etc. are designed to carry this current.  The system needs at least 5A for full functionality and for safety, the maximum permissible value is 25A (25000 mA).

Once you have entered all values, click the **Submit** button.

The controller will automatically reboot and you will receive a message that the device is attempting to connect to the WiFi you specified.  Watch the ESP32 controller at this point.

![04c_ESP32_BlueLED](https://github.com/user-attachments/assets/f10f3a0c-e736-4c13-ace4-1c0264774dba)

When first powered on, the red LED on the ESP32 will light solid.  If the controller successfully joins the WiFi, the blue LED will also light up.

If you have reinstalled the ESP32 into the controller and it is properly connected to the LED matrix and the ESP32 fails to join WiFi then the display will show:

![Image](https://github.com/user-attachments/assets/5dea47d7-ad0e-497b-9873-e8c7d4e9691a)

If the ESP32 does not appear to join the WiFi (blue light doesn’t turn on or the display shows "Join WiFi"), then use your mobile device to check and see if the **MatrixClock_AP** hotspot is still being broadcast.  If this hotspot is still available, it means that the controller failed to join the WiFi and has reverted to broadcasting the hotspot.  Join this hotspot again and repeat the onboarding steps above, assuring that the WiFi SSID and password are correct (these are CASE-SENSITIVE).  If you still have issues getting the ESP32 to join your WiFi, see the troubleshooting section of the Wiki.

### Obtaining the Controller IP Address

Once your controller has successfully joined your WiFi, you will need to know the IP address of the controller to reach the web settings page or to otherwise interact with the controller for options like rebooting, flashing updated firmware, etc. 

If the controller is connected to the LED matrix, the last two octets of the assigned IP address will be briefly shown during the boot-up process:

![04d_Matrix_IP](https://github.com/user-attachments/assets/33ffbaaa-7dda-419e-aabc-31da103e6126)

If the first two octets of your WiFi network are "192.168", then above example shows an IP address 192.168.1.182.  If you miss the IP address, simply reboot or power cycle the controller to get it to display again.  If you do not know the first two octets of your network, use another device like a computer, tablet or phone to look up the assigned IP address.  Assuming these are on the same wireless network, the first two octets for the controller should be the same as these other device(s).

You can also normally find the IP address assigned by visiting your router web interface.  Your router’s interface may look different from mine:

![04e_Router_IP](https://github.com/user-attachments/assets/7018fedd-b37e-47ce-9597-ed2631482179)

If your router recognizes the hostname, then you should be able to easily find your device and its IP address by just searching for the device name you gave it.  As you can see above, this is my second controller (named MatrixClock-02) and has an IP address of 192.168.1.182.  There is another system, MatrixClock-01, that I initialized to my WiFi earlier… and it has an IP address of 192.168.1.246.

Now with the IP address, launch a browser on any device (phone, tablet, computer) that is on the same WiFi network to see the settings page and to make changes.  See Using the Web Interface and Settings section for details on using the settings.

### Using a Mobile Hotspot for WiFi

Because the matrix is managed via a web site served by the controller itself, a valid WiFi connection is required for the system to function.  If you wish to sync the clock to an NTP server and/or report external temperature, an Internet connection is also required*. But what if you are using the system in a location (like a school for example), where WiFi is not available or it is a corporate/enterprise network and you are unable to use a simple UserID/Password to join?

If you have a mobile devices capable of broadcasting a WiFi hotspot, you can use this hotspot for the device's WiFi, although the initial onboarding is just a bit more tricky.  

Two devices may be required to onboard the controller because a device may not be able to broadcast a mobile hotspot and also join a wifi network at the same time. I was able to do this using a Samsung S24 (Android), but unsure if this will work with older Android or Apple devices.  For onboarding, the hotspot must be broadcasting and you must also be able to join the temporary hotspot being broadcast by the controller.  This may be easier with two devices, or necessary if your phone cannot broadcast a hotspot and join the controller’s hotspot at the same time.

Device 1: This is the device that will be broadcasting the mobile hotspot/WiFi network for the controller.  Start this device and begin broadcasting the hotspot.

Device 2:  This is the device that will be used to join the controller’s hotspot (RaceTimer_AP) and complete the onboarding.  Follow the normal onboarding process above using this second device. 

Once the controller has rebooted and successfully joined the hotspot/WiFi (indicated by the solid blue LED on the ESP32), you no longer need the second device or can also join this second device to the mobile hotspot/WiFi to access the controller’s settings with this device (you can use the first device to access the settings as well).

**Getting the IP Address when using a Hotspot**

You will still need to know the controller’s IP address to access the settings page.  However, since the controller is using the phone’s hotspot, the IP address won’t be in your router.  Instead, you'll need to get the IP address from the phone itself.  The method of doing this will vary greatly depending on the version of Android and/or if it is an Apple device.  Check your device's documentation or search online for how to determine the IP address of hotspot-connected devices.

**Special Note on performing firmware updates**

While you can use a mobile hotspot for changing the settings and even restarting or resetting the controller, the one thing that you should NOT do when tethered to a mobile hotspot is a firmware update.

First off, you will need to have access to the new firmware file (.bin) somewhere on the local network for uploading.  When connected to a mobile hotspot, this means that the .bin file would need to be copied to the local phone and be accessible.  You also do not want any “interruptions” during the upgrade process.  For this reason, it is recommended that you join/rejoin the controller to your normal WiFi network when doing firmware upgrades.  Note that you must do a controller reset to change WiFi networks. This is covered under Using the Web Inteface and Settings section.

### *No Internet Option

While WiFi is required to connect to the web settings page, it is possible to use the matrix clock without Internet connectivity, with these caveats:

- _NTP Sync_:  You will not be able to sync time to an external NTP server (e.g. pool.ntp.org). You can point the settings at a local NTP server if you have one, or you will need to maintain (and occasionally update) the date and time yourself.

- _External Temperature_:  The external temperature for your location (based on lat/long) is retrieved from OpenWeatherMap.  Without Internet connectivity, external temperature will always report 0°.  It would theoretically be possible to use a local outdoor temperature sensor, but this would require modifications to the firmware for either a physical wired sensor or to receive temperature values wirelessly via something like MQTT.  A future firmware update may provide additional options for obtaining the outdoor temperature, but currently OpenWeatherMap is the sole option.

- _New Features_: Obviously any new features added that require Internet connectivity would not be available.

Once the controller has been onboarded, it is recommended that you install the ESP32 and connect the controller to the matrix and any other peripherals if you have not yet done so.  All other settings and options will be maintained via the web settings interface.

### Initial Starting Values Incorrect
Do not be concerned if upon initial setup the displayed time is incorrect and/or the temperature value(s) show zero.  You still need to complete some initial configuration for things like time zone, temperature sources, etc.  But once the controller is onboarded, you can just go to the IP address to access the web settings and update these values.  This is covered in the Using the Web Settings section.
