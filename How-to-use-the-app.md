## Usage
RadioControl can be enabled and disabled with a toggle switch on the main screen

##### How to use the SSID disabler
###### Instructions for latest Stable release (v4.0)
`The SSID disabler is used to pause execution of the app. Basically, if you select the Google Public Hotspot, whenever you connect to that network, the app will NOT disable the cellular radio`
* First, swipe open the drawer from the left side
* Click Settings, then click Network Settings
* Select the SSID(s) you want the app to be disabled on
* Press OK and test it out
* **Side note**: To reset the SSID list, click the clear networks settings button below


##### How to use the Network Connectivity Notification Service (Experimental)
###### Instructions for latest Stable release (v4.0)
`The Network Connectivity Notification alerts you if the current WiFi network is not connected to the internet. This is important as, without the internet, VoIP and SMS over WiFi services will be unavailable, along with other internet based services`
* Open the app
* Swipe the drawer open from the left side of the screen.
* Click Settings
* Click the Enable internet access alert
* **Optional** Click Notification settings below and check whichever settings you need. By default, they are all disabled. 
* If you like, you can test it out on a dummy network to see if it works.
* **Side Note**: The current release `v4.0` has a small bug where the notification sometimes shows up on WiFi connection. Therefore, the service is still experimental. You can always check for internet access yourself by opening a web page or doing a speed test

##### How to use enable developer mode (For debugging)
###### Instructions for latest Stable release (v4.0)
`Developer mode displays five buttons on the main screen. A link speed test, ping test, airplane service test, night mode disable, and cell radio toggle. When pressed, the link speed button will show your current link speed to the connected WiFi router. The ping test button will let you know if your current connection is able to connect to the internet. The airplane service test will periodically recheck that either the cell radio or airplane mode is off or on respectively. The Night mode cancel disables the experimental night mode. The cell radio toggle button toggles the cell radio on or off`
* Open the app
* Swipe the drawer open from the left side of the screen.
* Click about
* Click the version number 7 times, a toast will let you know that you enabled developer mode mode
* When you return to the main screen you will see the link speed and ping test buttons.
* **Side Note**: Developer mode can be disabled the same way it was enabled

##### How to use the Alternate Root Command
###### Instructions for release(v4.1-beta8+)
`This runs a command that disables the cell radio, basically like taking out your SIM card when connected to WiFi, then reconnecting it when you lose WiFi. The standard command enables Airplane mode which for some reason disables Bluetooth for some users.`
* Turn off WiFi/ Be on LTE
* Wait for the app to turn off airplane mode and go to LTE(Do this manually if it doesn't work)
* Open the app
* Swipe the drawer open from the left side of the screen, or tap the hamburger icon on the top left
* Click Settings
* Click Alternate root command(make sure it is checked)
* Accept the location permission(Needed to check cell radio information)
* Turn on WiFi and check that the cell icon goes blank, that means it worked

##### How to use the Phone Call Check
###### Instructions for release(v4.1-beta8+)
`This check for an incoming/outgoing call and will turn the cell radio/turn off airplane mode when the call connects. This is so you can leave a wifi network without dropping the call`
* Open the app
* Swipe the drawer open from the left side of the screen, or tap the hamburger icon on the top left
* Click Settings
* Click Enable Phone Call Check
* Accept the phone state permission (Needed to check phone states)
* Test it out and let me know if it doesn't work

##### How to use Optimizations
###### Instructions for release(v5.0-beta2+)
`There are three types of optimizations in the App's settings. Battery Optimization, Background Optimization, and Alternate Root Command`

###### Battery Optimization
`This is an android setting that allows the app to be awake regardless of if Android is Dozed`
* It allows the app to continue detecting drops in connection while still not consuming a percent of battery

###### Background Optimization
`This makes the app use a background service to execute its commands, as opposed to running it on the main thread`
* Might work better with Intelligent mode but this mode is experimental and only used in betas

###### Alternate Root Command
`When the app detects that a wifi network was joined, it automatically disables the cell radio. When that same wifi network connection drops, the app enables the cell radio again. (The normal command automatically enables airplane mode on wifi connect, and on disconnect, disables airplane mode to restore the network connection)`
* Prevents Bluetooth disconnect caused by Airplane Mode
* Much faster than Airplane Mode