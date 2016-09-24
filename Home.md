
**RadioControl** is an android app that auto toggles wifi and cell radio for maximum battery life

## Installing

Download the latest **Play Store** release here
* https://play.google.com/store/apps/details?id=com.nikhilparanjape.radiocontrol

Download the latest **Stable** release here
* https://github.com/indianpoptart/RadioControl/releases/latest

Download the latest Beta release
* https://github.com/indianpoptart/RadioControl/releases/tag/v3.0-beta9

Download the latest Alpha release
* https://github.com/indianpoptart/RadioControl/releases/tag/v2.1-alpha7

## FAQ
**Q: The app isn't switching wifi/airplane mode on/off**

`A1: Check to make sure that you have root access, and that your Su manager app is allowing RadioControl to run root commands`

`A2: Try toggling the on/off switch in the main screen`

**Q: I entered my SSID but the app isn't working**

`A: Sorry about the bad wording in the app(Fixed in v3.0). When you connect to a WiFi network, the app checks the entered ssids. If the current ssid matches the one in the list, the app pauses execution. It runs automatically, and usually most people don't need the SSID disabler unless a certain WiFi network doesn't support VoIP or SMS over WiFI`

**Q: The app crashes when trying to switch airplanemode/wifi**

`A: Open the navigation drawer(swipe from the left) and click settings. Click network settings and then press OK when a dialog shows up. It should start working without crashing (Fixed in v3.0)`

**Q: I'm having a problem with Bluetooth disconnects, or other airplane mode related problems**

`A1: Download the latest beta, and go into settings and enable Alternate root mode. This should only disable the cell radio and has nothing to do with airplane mode`

**Q: I'm having a problem with the above solution and my radio wont enable**

`A1: Disable the alternate root mode and toggle airplane mode to fix any problems. Contact me and let me know your device and OS. If possible, give me a logcat reading for RadioControl`

**Q: What even is the alternate root mode?**

`A1: It runs a command that disables the cell radio, basically like taking out your SIM card when connected to WiFi, then reconnecting it when you lose WiFi. The standard command enables Airplane mode which for some reason disables bluetooth for some users. To enable this, first turn off WiFi, and wait for LTE/3G to show up. Then go into the app settings and click Alternate root command. Enable WiFi, and you will notice that the cell bars have gone blank. That means it worked!`

## Usage
`RadioControl can be enabled and disabled with a toggle switch on the main screen

##### How to use the SSID disabler (Experimental)

###### Instructions for latest Stable release (v3.0)
`The SSID disabler is used to pause execution of the app. Basically, if you select the Google Public Hotspot, whenever you connect to that network, the app will NOT disable the cellular radio`
* First, swipe open the drawer from the left side
* Click Settings, then click Network Settings
* Select the SSID(s) you want the app to be disabled on
* Press OK and test it out
* **Side note**: To reset the SSID list, click the clear networks settings button below

###### Instructions for previous Stable release (v2.0)
`The SSID disabler is used to pause execution of the app. Basically, if you select the Google Public Hotspot, whenever you connect to that network, the app will NOT disable the cellular radio`
* First, open the app
* Click the Enter SSID field
* Type in the SSID you wish to disable
* Press save
* Test it out
* **Side note**: To reset the SSID list, click the clear button below the enter ssid field

##### How to use the Network Connectivity Notification Service (Experimental)
###### Instructions for latest Stable release (v3.0)
`The Network Connectivity Notification alerts you if the current WiFi network is not connected to the internet. This is important as without internet, VoIP and SMS over WiFi services will be unavailable, along with other internet based services`
* Open the app
* Swipe the drawer open from the left side of the screen.
* Click Settings
* Click the Enable internet access alert
* **Optional** Click Notification settings below and check whichever settings you need. By default, they are all disabled. 
* If you like, you can test it out on a dummy network to see if it works.
* **Side Note**: The current release `v3.0` has a small bug where the notification sometimes shows up on WiFi connect. Therefore, the service is still experimental. You can always check for internet access yourself by opening a webpage, or doing a speedtest

##### How to use enable developer mode (For debugging)
###### Instructions for latest Stable release (v3.0)
`Developer mode mode displays two buttons on the main screen. One for a link speed test, and the other for a ping test. When pressed, the link speed button will show your current link speed to the connected WiFi router. The ping test button will let you know if your current connection is able to connect to the internet.`
* Open the app
* Swipe the drawer open from the left side of the screen.
* Click about
* Click the version number 7 times, a toast will let you know that you enabled developer mode mode
* When you return to the main screen you will see the link speed and ping test buttons.
* **Side Note**: Developer mode mode can be disabled the same way it was enabled