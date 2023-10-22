# At Track & Tide we are trying to make our own dash for our 4x4 vehicle. 

***

NOTE: I would not suggest anyone else use this repo or copy this idea, we just don't know if it is going to work out yet. This is just a place to collect our thoughts and keep our files for updates as if we do an update/recovery it would wipe all our changes/settings using the standard repo. This wiki is also NOT a HOW TO, it is a hint so we remember what we are doing and what was done, as such there are lots of gaps in the information.

NOTE 2: Github is not up to date with the wiki notes, when a complete stable setup is complete it will be updated.

***

We have the following components so far:
* Wisecoco 14inch ultrawide 3840 x 1100px (Physical 354x154mm)(Screen 346x101mm)
* Raspberry pi 4 B 8gb
* Dual Canbus Pi hat (have since purchasing found there was a newer version with power converter on the hat)
* GLONASS NEO-M8N GPS Module UBLOX GPS 
* GPS antenna 3m with SMA connector
* 9-DOF Orientation / Rotation / Gforce etc IMU - BNO085 (Did not work reliably with i2c using hardware at many tested frequencies inc recommended 400000 at which it did not work at all, i2c software tests were better but still unreliable)
* Pi OS 64 bit desktop version was installed 

We did many attempts to use cross compilation but gave up after countless issues getting the setup to cross compile. In the end we used apt to get the qt packages and are compiling on device.


## DONE:
* Setup cross compile environment. - Given up
* Setup install with PowerTune - Partially working so far. Not all dash layouts are available and due to the widescreen the layouts are all weird.
* Make app work in cli. - Done. required adding a startPowerTune.sh script with screen size, QT_QPA_PLATFORM=eglfs & the executable location.
* Setup boot to cli 
* Adjust size of onscreen keyboard and top handle to liking
* Layout - Gauges - GPS - Corrected but issue with API key
* Layout - Settings->Main - Center and scale to fit interface
* Layout - Settings->Senshat - Scale Switches x 3 and change grid to suit 2 col 3 row setup
* Layout - Settings->Dash Sel. - Increase select box sizes
* Layout - Settings->Network - Increase flick text area size, adjust button/input grid to fit.
* PowerTune.service created and enabled
* autostart powertune
* Increase console text size with `sudo dpkg-reconfigure console-setup` Encoding = UTF-8,  Character set to support=Guess optimal character set, Font = TerminusBold, Font size= 16x32. 
* Updated splashscreen image (not animated)
* Added new Tab "Style" for the settings pages. Removed the tab borders(just a personal preference). Styles items saved as QML Settings in the SerialSetting.qml file.
* * Style - Background color (also active tab)
* * Style - Inactive Tab color
* * Style - Tab font (Active & Inactive)
* * Style - Tab font color
* * Style - Inactive Tab font color
* * Style - Label font
* * Style - Label color
* * Style - Secondary Label font
* * Style - Secondary Label color

* Add Brightness to Canbus - Hardcoded to UDP 900 for now
* Add SwipeView to Canbus - Hardcoded to UDP 950 for now
* Added Plymouth. Edited pix theme to add cummins logo. Edited /boot/config files to remove display of logging. Running into some issues with Rebooting through Powertune interface where it shows the splash then blank screen, lights on pi, but no change tty or ssh in. Hard reset boots fine. Checked code seems like a simple sudo reboot is called so unsure why it would be an issue. All reboots from ssh or tty direct work fine though.
* Connect GPS module - vcc, gnd, (tx on gps to rx(pin10 aka gpio15) on pi). Remove from /boot/cmdline.txt the following text `console=serial0,115200`.  Stop and disable the ttyAMA0 services with `sudo systemctl stop serial-getty@ttyAMA0.service` and `sudo systemctl disable serial-getty@ttyAMA0.service`.
* Created a sample Navigation layout with ability to overlay gauges.
* * Added Gauges/createGPS.js based off createText but with all parameters removed(need to make it configurable later)
* * Modified dash3 to have a new Add GPS button (this made the button layout uneven, need to add to other user dash's or make a separate dedicated one)
* * Updated the qrc file to include the new file
* Used "process" to run ddcutil takes about 7 seconds to update brightness, this may be a monitor specific issue. Default rpi brightness code commented out. Created a daemon to also control brightness. New daemon would be required for each specific device as id and location of bits would change, unless a config file was used..... (OLD NOTES - Use ddcutil to control the display brightness over hdmi. C Api available but here command line examples shown `ddcutil setvcp 10 100` or `ddcutil setvcp 10 100 --bus 21` set Display 1 to 100%. 10 is the id for Brightness and 100 is the % of brightness capable. For multiple displays check ddcutil detect --verbose, the I2C bus location of /dev/i2c-21 in the prior example means you can use the 21 for the bus ID to affect only that screen(i think). Detect display type (ddcutil detect?) Test if it has the brightness option (ddcutil getvcp 10) - YES IT DOES  Apply change to brightness as requested, will require updating powertunes default drag down control (find all monitors & store. read and store display brightness/'s. On open panel Create a slider or + - buttons for each monitor. Check brightness (not sure about how quickly this can be called for a slider). Update stored brightness and display value + update slider to position. On + - press or slider position change by user update brightness. Add light sensor to control brightness and extra button for override with standard controls - maybe only button controls, or add controls to canbus'able / daemon commands.)

## TODO:
* Reconfigure all layouts to suit screen (lot of work, maybe just important / often used ones)
* * Layout - Mediaplayer
* * Increase size of buttons on all menus
* * Either contain to a more square aspect ratio or add scroll to the configure Main, ??, Network tabs. So the interface does not overflow the screen. Possibly a setup config file with all the sizes would be suitable. 
* Edit all git references to point to TNT repo
* Learn how to push from pi to TNT repo
* Figure out how to use qtcreator, currently just using vi
* Hide mouse cursor (inactive or location).  
* * Test 1 - Hide in main.cpp using `#include <QCursor>`  and `app.setOverrideCursor( QCursor( Qt::BlankCursor ) );` in the main. Outcome: hides cursor always.
* * Test 2 - Hide mouse in startupscript `#export QT_QPA_EGLFS_HIDECURSOR=1` Outcome: hides mouse completely does not show when moving so you don't know where it is. 
* Create layouts
* * Standard Patrol dash layout - in progress
* * TNT themed dash layout - in progress
* * GPS / Maps background with overlay gauges - in progress
* Settings Style's - add Font details (size, color, face) for Tabs(selected/not), Labels, contrasting label, etc... DONE MOSTLY - need to do, input fields, small & large switch version.
* Add power converter
* Consider if battery backup is a good idea
* Add 9 dof and create vehicle pitch and roll graphics
* Fix maps - Partially complete, created a clean background item that can be place for full screen map. Needed a in-between http server to point the QT map request to so it could modify the tiles used. Need to make more modular and configurable from settings.
* Build case / mount. 50% complete. Screen mount is made, need to make mount for Pi and add on modules so they can be remote mounted and not inaccessible behind the screen.
* Figure out sleep / shutdown / restart strategy with door open / key in / acc / start conditions.


* 9-DOF - trouble shoot i2c and also try SPI and Uart. Note though the gps is currently using uart. Update Sense settings page and other dash's eg, gforce to use the new device.
* Test with bluetooth - edit  /etc/systemd/system/dbus-org.bluez.service 
** "ExecStart=/usr/lib/bluetooth/bluetoothd -C"
** "ExecStartPost=/usr/bin/sdptool add SP"
** Start bluetooth daemon "systemctl start bluetooth"
** Run "bluetoothctl"
** "power on"
** "sudo rfcomm bind rfcomm0 [macaddress]
** symlink the ttyUSB0 to rfcomm0 "sudo ln -s /dev/rfcomm0 /dev/ttyUSB0"
** if screen installed "screen /dev/ttyUSB0" and sent "atz" to check for a response. 
** Might have missed some notes above but, if you get a response from screen, at this point it 'should' work via bluetooth instead of by usb serial.
** Gave up on bluetooth elm327. ymmv
................


* Update the touchDoubleTapDistance as it is currently to hard to double tap with the pixel density. Further reading states the items in QT are read only and double tap distance is done by the operating system. Trying scaling factors and dpi and not 100% sure but may be helping. 


## ISSUES:
* Did a restart and lost custom dash 1 for some reason. Need to check where saved and make sure it is not lost during update/restarts. It was only a restart when it disappeared though.
* Need to check why different dashboard sets appear depending on how the program is started. Service vs direct call of startupscript.


## NOTES:
* Source goes in /home/pi/src 
* Build goes in /home/pi/build v5 
* Build goes in /home/pi/building v4
* v4 or v5 is determined if there is a /home/root directory from the yocto build for v5
* User dashboards go in /home/pi/UserDashboards
* Some images go in /home/pi/Logo
* Cannot get Gif's to run with modified code for the Splash Screen. Tried AnimatedImage, image will shows but does not animate. Tried re-making gifs without optimisation and still failed. Made a standalone example and also added to settings screen with success. Maybe too much processing load for the splash as it loads the dashes. Also tried `Video {}`, it does not show at all and it has error `failed to start video service due to main thread blocked`. Broke the pages loading when editing Main.qml and the firstdash would not load and overwrite the Intro.qml and that allowed the if animation to be played.
* Dual can bus can be setup to speak to itself for testing. Add `dtoverlay=mcp2515-can0,oscillator=16000000,interrupt=23` `dtoverlay=mcp2515-can1,oscillator=16000000,interrupt=25` and `dtoverlay=spi-bcm2835-overlay` to /boot/config.txt. Can 0 is setup by powertune, second can be setup with `sudo ip link set can1 up type can bitrate 500000`. 
* CAN ecu selection on the main settings page starts the udp receiver on port 45454. Installing netcat you can directly send udp with `nc -u localhost 45454` and then send messages like `199,100` for which 199 is the id for Speed and 100 is the speed value. Another example would be `179,3000` for a engine RPM of 3000. Gauge udp id's can be found in udpreceiver.cpp line 70 and on. If testing like and getting weird values for rpm or speed turn off the smoothing in settings main page.

