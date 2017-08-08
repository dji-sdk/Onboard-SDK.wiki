### Contributed by [jhmoon999](https://github.com/jhmoon999) on 07/14/2017
---
_This info is current as of August 2017._

I had a lot of issues connecting the Raspberry Pi to the Matrice 100, but I finally got the sample running on the simulator and can now try out the programmatic feature. Here are some of the things to watch out for if you are having the same problems connecting the two as I had:

## Common:

* Make sure the Onboard SDK files downloaded are correct. It should be branch **3.2** for Raspberry Pi 3, and branch **raspberrypi-support** for Raspberry Pi 2. **Edit Aug 8**: The newest branch 3.3 now supports M100.
* Make sure the **UserConfig.txt** is correctly updated with the App ID and Key. Make sure the baudrate in this file matches the one in DJI Assistant 2's SDK tab. Make sure the device is correct (if you are using a USB to TTL, device is** /dev/ttyUSB0**; if you are using GPIO serial port pins, device is **/dev/ttyS0** (also try **/dev/serial0**) for RPi3 and **/dev/ttyAMA0** for RPi2).
* Make sure "Enable API Control" is ticked off on DJI Assistant 2's SDK tab and that the controller is on Mode F.
* Make sure you're allowed to write to the drone with **$ sudo usermod -a -G dialout $USER**.
* Newer versions of RPI 3 have UART communication disabled by default. It has to be enabled in **/boot/config.txt** by adding **enable_uart=1** at the end of it.

## Other:

* Make sure your Raspberry Pi pins are connected to the UART cable of the drone correctly. The **TX** of the RPi should connect to the **RX** of the drone, and the **RX** of the RPi should connect to the **TX** of the drone.
* If you are using **raspberrypi-suppor**t branch and receive a **drone version error**, in osdk-wrapper/src/LinuxSetup.cpp, **uncomment** line 201 (api->SetVersion).
* If you are using 3.2 branch and **cannot cmake**, in contrib/DJIConfig.cmake, add **set(LSB_VER "14.04")** before the last block of if statements.
* If you are continually getting an **activation error** like "Make sure DJI GO is turned on and connected to the internet so you can contact the server for activation," are you using an iOS phone? I initially used an **iOS** phone for activation but it's bugged. I used a friend's **Android** DJI GO app for activation and it worked.
Hope this helps!
---

Rev 2: Added info regarding 3.3 support for M100

