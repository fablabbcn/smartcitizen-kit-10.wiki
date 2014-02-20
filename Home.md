## Technical information

### Hardware and Firmware documentation

* [General Hardware Information.](Hardware)
* [How to configure the kit using serial commands.](Serial-Configuration)
* [How to make your own shields](Making-a-Shield)

## Getting Started

### Quick guide

<iframe src="http://player.vimeo.com/video/67899036?title=0&amp;byline=0&amp;portrait=0" frameborder="0" width="500" height="281"></iframe>

### Download and install Arduino IDE

The first step to use and configure a SCK is getting the _Arduino IDE_, which is nothing more than the program you use to upload a program (also called sketch) to an Arduino board. You can [download](http://arduino.cc/en/Main/Software) the appropiate binaries for your operating system from the official website of Arduino. Install drivers if necessary and get the system up and running, as described in the [official website](http://arduino.cc/en/Guide/HomePage) (choose your OS). The SCK core is a modified Arduino, thus you have to select it in the type of board in the Arduino IDE as follows:

* For SmartCitizen Kit version 1.0 (Goteo campaign) select `Tools/Boards/Arduino Leonardo` on the Arduino IDE (ATmega 32U4 at 16Mhz) 

* For SmartCitizen Kit version 1.1 (Kickstarter campaign) select `Tools/Boards/Lylipad Arduino USB` on the Arduino IDE (ATmega 32U4 at 8Mhz) 

![Arduino IDE window](http://test.smartcitizen.me/img/Post/6-ArduinoIDE.png)

We are continuously making improvements of the firmware, the best way to get the most stable and reliable version is to follow the instructions when you get your kit:

*   You will always find the latest stable release to download [here.](https://github.com/fablabbcn/Smart-Citizen-Kit/releases/latest)

Next open the main file, `Sck_*.ino`, with the previously downloaded IDE and press the _Upload_ button or _CTRL+U_, which will upload the program to the board.

#### Board versions:

New Smart Citizen kits are running in 3.3v thanks to an improvement by our team, this means you will have to change to board type on the _Tools&gt;&gt;Boards_ as following:

* For SmartCitizen Kit version 1.0 (Goteo campaign) select `Tools/Boards/Arduino Leonardo` on the Arduino IDE (ATmega 32U4 at 16Mhz) 

* For SmartCitizen Kit version 1.1 (Kickstarter campaign) select `Tools/Boards/Lylipad Arduino USB` on the Arduino IDE (ATmega 32U4 at 8Mhz) 

For developers:<span style="font-size: 0.8em;"> If you have Git installed in your machine you can just type the following in your terminal: </span>`git clone git://github.com/fablabbcn/Smart-Citizen-Kit.git`

### Configuring the SCK

First of all, you shall create a user account in the platform. To do so, go to our [Register](http://smartcitizen.me/users/add) section. Once the account is created and confirmed, log in to the website and press the _Add Smart Citizen Kit_. Afterwards you have to fill in all the fields. To better geolocate your SCK you can directly click the map to indicate a precise location.

#### Board versions:

You will need to select V1.1 in the version menu. V1.0 is for Goteo campaign kits and it is not compatible with new versions.

![Adding a SCK](http://test.smartcitizen.me/img/Post/6-add.png)

If you downloaded the latest version of our firmware or stayed with the default one now the board knows "what to do" but it also has to be able to upload all gathered information to the Internet, thus you need to configure your network. You can easily do this inside the very own platform. To do so, go to the [Dashboard](http://test.smartcitizen.me/users/dashboard) and select the _Sensors_ tab, where you'll see sensor board you just registered. Inside that sensor tab, press the _Configure_ button.

![Configuring the SCK](http://smartcitizen.me/img/Post/6-Screen_Shot_2013_06_01_at_5_07_46_PM.png)

Your browser will probably ask for permissions to run a Java applet, where you shall press the _Run_ button.

![Giving permissions to the Java applet](http://test.smartcitizen.me/img/Post/6-applet.png)

#### Notes on Java:

Oracle just released a new java version a few month ago, this Java increases the security settings and will not run any Java Applet which is not signed. In order to run the Smart Citizen Java Applet you must go to your [Java Control Panel](http://www.java.com/en/download/help/jcp_security.xml) and set the _Security Level_ to _Medium_. This panel is available under Windows, Mac and Linux on the _Control Panel_ or _Preferences Panel_ menu.

![Configuring the Java Security Options](http://smartcitizen.me/img/Post/6-java.png)

For Mac users we remember you that Java is not supported under Google Chrome (Java runs at 64-bits while Chrome stills runs on 32-bits) we encourage you to use Safari or Firefox instead.

#### Register the kit:

Once the webpage is fully loaded, enter the appropriate section and select the ESSID, its password, the encryption scheme it uses (WEP, WPA, WPA2 or open) and the kind of antenna the SCK will be using (internal or external). Finally press the _setup the kit_ button and the applet will do the rest for you.

After waiting a few seconds, you'll find below a subsection called _register the kit_, where the MAC address of your WiFly module shall be loaded automatically. Note that this is not the full MAC address but the last 12 digits. You can also perform this step manually by having a look at the WiFly module and writing the short address yourself.

Now you're ready to go. After 1-5 min you should see that your sensor started transmitting information. Remember, sharing is caring.

On the other hand, you can browse the code and "hardcode" all these values in the config file, named `SCKBase.ino`.