### General Info

The matrix consists of 5V WS2812b LED strips and an ESP32.  The firmware expects a configuration of 25 LEDs horizontally x 16 rows of LEDs wired in a serpentine pattern.  The incoming data line (first pixel) is located in the lower left corner.

![Matrix_Layout_Diagram](https://github.com/user-attachments/assets/09d3f0cd-128a-4c11-80e5-b87b557f74a8)

![Matrix_Layout_Photo](https://github.com/user-attachments/assets/698bcefb-2177-4694-936c-e92a3922d76b)

The primary clock controller uses an ESP32.  My build uses a standard 30-pin NodeMCU-style board.  Other ESP32 boards should work, but they have not been tested and may require wiring or minor firmware changes.  

Other components, such as a rotary encoder, temperature sensor, push buttons, etc. are standard, low-cost components that can be easily sourced online from someplace like Amazon.

**IMPORTANT**

Changing the layout, number or types of LEDs or certain other hardware components _will_ require changes to the firmware.  This is **NOT** something that will be implemented in this repository.  If you wish to use a different layout, format or type of LEDs, you will need to fork/clone the code and make those changes yourself.  I will not implement any feature requests for hardware other than the components specified in the build instructions (see written article linked below).

Only 5V LED strips can be used.  Most LED strips of other voltages are not individually addressable.  For example, most 12V LED strips can only be controlled in groups of 3 LEDs and 24V in groups of six LEDs.  Since the features of the clock require individual LED pixel control, 5V LED strips are really the only viable common option.

However, you _can_ change the overall size of the clock by selecting WS2812b LED strips with a different number of LEDs per meter, as long as you maintain the 25 x 16 layout. The actual dimensions might vary depending upon how you build the wooden enclosure, but here are my approximate dimensions for my builds using different densities of LEDs:

- 60 LEDs/m will result in a clock that is approximately 21" x 15" (53 cm x 38 cm).
- 100 LEDs/m will result in a clock that is approximately 15" x 8.5" (38 cm x 22 cm).

You _could_ theoretically use 30 LEDs/m but that would result in a clock that is double the size of 60 LEDs/m (almost 4 foot x 3 foot!). Because it is important to maintain LED spacing both horizontally and vertically, using a higher density like 144 LEDs/m would require LED strips to overlap to maintain spacing.

For these reasons, either 60 LEDs/m or 100 LEDS/m are currently the only realistic options.

Again, refer to the following for hardware used, wiring diagrams and build details:

YouTube Video: [ESP32 LED Matrix: Multi-Function with FULL WLED and more!](https://youtu.be/nE2EDA_VE_Y)

Blog Article: [An ESP32 LED Matrix Clock, Scoreboard, Timer and more with FULL WLED](https://resinchemtech.blogspot.com/2025/01/matrix32.html)

Once the initial installation is completed, all control and settings will be available via a web interface.

### Terminology
This build optionally contains a second controller that runs WLED and an auto-switching feature allows the data signal to the LEDs to switch between controllers.  However, having two controllers and two different display modes may lead to confusion about which controller/display is being referenced.

Throughout this wiki and other documention, the primary controller (the ESP32 where this repo's code is installed) may be referred by one of the following terms:
- Primary Controller
- Clock Controller (even though it has many more modes than time/clock)
- Clock Display (referring to output on the matrix diplay)

As a general rule, if the term "clock" is used, it is referring to the primary controller/display output.  _WLED_ or _secondary controller_ will be specifically used when referring to the non-primary/clock controller.

