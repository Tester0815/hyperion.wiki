### 1 I have color differences between first and last LED
Make sure you connected at the end of your strip the voltage (5V and GND) again with a (prefered) direct wire between power supply and led strip. We recommend to use a 1mm² cross section to prevent voltage drop under (100% brightness) white.
### 1. I use an external grabber (hdmi splitter/hdmi2av converter) and my leds do strange things?
Before you open an issue, please check if it is working with the internal grabber
-> Use OSMC/OpenELEC, install hyperion and start a movie and check if the internal grabbing behaves the same!
Your hardware may be the fault

### 2. My LEDs start to light up, even when Hyperion is shutdown?
We are not sure about the exact circumstances but the DATA wire collect signals maybe out of the air or through the shutdown pi. It is not possible to prevent that.
Please make sure that you cut the power to your LEDs too, if you don´t use it!

### 3. All colors are shifted (more/or less)
Your HyperCon setting "1st LED offset" is not setting up properly, make sure LED zero is at the position where you input your DATA signals into the strip

### 4. My colors are not shifted, but "red" seams to be "green" when i send "red" (or another/more combination(s)!)
Your "RGB Byte Order" in HyperCon is not setting up properly, check with a R/G/B color which one(s) is(are) wrong and change your RGB order accordingly -> if you don´t understand what we mean just try out all settings and restart hyperion after each try.

### 5. My RGB Byte Order is right but after checking 3 too, my colors are still shifted!
Your "Direction" in HyperCon was not set properly, check that the direction of the TV simulation corresponds with your own construction at your TV. FRONT VIEW!

### 6. Kodi settings won´t work / Kodi Connection ERROR
You have to configure your Kodi the right way - make sure the remote settings are enabled!

In Kodi navigate ->System->Services->Remote control
enable "Allow remote control by programs on this system"
and "Allow remote control by programs on other systems" (you need both, even on the same system)

### 7. Kodi Check: Is it possible to connect to another Kodi at the same network to get the play state?
Yes, you could use your Kodi on Windows/MAC/Linux and another Pi too. Make sure the remote options are enabled 

### 8. Kodi Addon: I use the official Kodi addon on an Android box/system but it won´t work or flicker!
Disbale the hardware acceleration, it is not possible to include it! Please don´t ask!