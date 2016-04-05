### 1. I use an external grabber (hdmi splitter/hdmi2av converter) and my leds do strange things?
Before you open an issue, please check if it is working with the internal grabber
-> Use OSMC/OpenELEC, install hyperion and start a movie and check if the internal grabbing behaves the same!
Your hardware may be the fault

We are not sure about the exact circumstances but the DATA wire collect signals maybe out of the air or through the shutdown pi. It is not possible to prevent that.
Please make sure that you cut the power to your LEDs too, if you don´t use it!

### 2. My LEDs start to light up, even when Hyperion is shutdown?
We are not sure about the exact circumstances but the DATA wire collect signals maybe out of the air or through the shutdown pi. It is not possible to prevent that.
Please make sure that you cut the power to your LEDs too, if you don´t use it!

### 3. Kodi Connection ERROR
You have to configure your Kodi the right way - make sure the remote settings are enabled!

In Kodi navigate ->System->Services->Remote control
enable "Allow remote control by programs on this system"
and "Allow remote control by programs on other systems" (you need both, even on the same system)

### 4. Kodi Check: Is it possible to connect to another Kodi at the same network to get the play state?
Yes, you could use your Kodi on Windows/MAC/Linux and another Pi too. Make sure the remote options are enabled 

### 5. Kodi Addon: I use the official Kodi addon on an Android box/system but it won´t work or flicker!
Disbale the hardware acceleration, it is not possible to include it! Please don´t ask!