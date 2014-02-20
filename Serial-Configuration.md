### Setup your Kit using the serial communication

In this tutorial we will configure your Smart Citizen Kit (SCK) by using the Serial communication. We will register your Wi-Fi settings into the SCK and save the SCK’s MAC address in our server.

The SCK, like most Arduino chips, has the ability to communicate through serial communication (when plugged with the USB cable). The SCK uses the WiFly module to communicate with your Wi-Fi router. Through serial, we will send the commands directly with this module to set your Wi-Fi settings and extract the MAC address used by our server to verify your identity.

This tutorial works for both SCK v1.0 (from the Goteo crowdfunding campaign) and SCK v1.1 (from the KickStarter crowdfunding campaign), independently from the firmware version.

This tutorial have been tested with Arduino 1.0.5. We strongly recommend not to use the Beta version of Arduino IDE as we encountered issues with drivers and serial communications.

![arduino IDE](http://smartcitizen.me/img/Post/10-Screen_Shot_2014_02_19_at_11_10_37_PM.png)

#### Configure Wifi Setting

- Open Arduino IDE

- Connect your SCK via USB

- Choose the right USB port (generally the last one)

- Select the right board: Leonardo for SCK v1.0 (Goteo) or LilyPad for SCK v1.1 (Kickstarter)

- Open the serial monitor in the Arduino IDE (button at the top-right of the main window)

- Set the options to "115200 baud" and “No line return” (drop-down menu at the bottom-right of the monitor window)

- Wake up the module and activate the Wi-Fi command mode:
`$$$`

- Change to “Carriage return” option (drop-down menu at the bottom-right of the monitor window)

- Add a new SSID to memory by typing :*
`set wlan ssid XXX`

- Add a new phrase to memory (optional, password for WPA1 &amp; WPA2):*
`set wlan phrase XXX`

- Add a new key to memory  (optional, password for WEP &amp; WEP64):*
`set wlan key XXX`

- Add an authentication method into memory (replace XXX by “0” for Open,  “1” for WEP, “2” for WPA1, “4” for WPA2, “8” for WEP64):
`set wlan auth XXX`

- Add an antenna type into memory (replace XXX by “0” to use the internal antenna or “1” if you use an external antenna):
`set wlan ext_antenna XXX`

- Get the MAC address of the kit
`get mac`

- Copy / Save the answer for further use

- Exit and go back to the normal operational mode
`exit`

<small>*replace XXX with your value, filling any space with the dollar character ( $ ).</small>

#### Register your kit online

- Go to the configuration page of your kit (replace XXX with your kit id)*
[http://smartcitizen.me/devices/configure/XXX](http://smartcitizen.me/dashboard)

- In the MAC address text input, paste the MAC address given by the command _get mac_. It should be something like: _00:06:66:21:17:33_

- Click _Register the kit_

You are now done with the manual configuration of your SCK. Wait for a few minutes to see your data coming on the server and being displayed on the web page. You can also check that everything is ok by looking at the Arduino serial monitor. Debug messages coming from your SCK should look like this :

<pre style="font-size: 60%;">SCK Waking up...
SCK Connected!!
updates = 1
Posted to Server!
Old connection active. Closing...
SCK Sleeping
*******************
Temperature: 24.7 C
Humidity: 36.6 %
Light: 21.5 %
Battery: 96.3 %
Solar Panel: 5.238 V
Carbon Monxide: 1180234.624 kOhm
Nitrogen Dioxide: 8.614 kOhm
Noise: 10 mV
Wifi Spots: 3
UTC: 2014-2-19 20:26:10
*******************</pre>

If you want to explore further options with the WiFly module, a full list of commands is available at:

[https://github.com/fablabbcn/Smart-Citizen-Kit/blob/master/sck-commands.md](https://github.com/fablabbcn/Smart-Citizen-Kit/blob/master/sck-commands.md)

If you encounter any issue, please share your problem on the forum :

[http://forum.smartcitizen.me/](http://forum.smartcitizen.me/)