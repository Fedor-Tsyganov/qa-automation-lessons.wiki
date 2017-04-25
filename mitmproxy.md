# mitmproxy installation & setup guide

## How to install and run mitmproxy

**via Homebrew**

This is the easiest way.

` $ brew install mitmproxy                             `

` $ mitmproxy               # it will launch mitmproxy `


By default mitmproxy will run on your localhost and port 8080

## How to configure your Android device

**Your android device and your mac must be on the same network!**

Android:

 1. Go to **_Settings_** menu
 2. Go to **_Wifi settings_**
 3. **_Longpress_** your wifi connection
 4. Click on **_Manage network settings_**
 5. Click on **_advanced options_**
 6. Change Proxy to Manual mode
 7. Enter your laptop's IP address in Proxy host name  (*) see below
 8. Enter **8080** in proxy port
 9. Click **Save** button
10. Open terminal
11. Type following commands: 

` $ cd ~/.mitmproxy `

` $ adb push mitmproxy-ca-cert.cer /sdcard/Download/mitmproxy-ca-cert.cer `

12. Open any File navigator in android and go to 

* > Internal storage > Download

13. Click on **mitmproxy-ca-cert.cer**
14. At this point it will ask for your pin and after you enter it, you should be good to go


## How to configure your iOS device

This [page](http://jasdev.me/intercepting-ios-traffic) explains in great detail how to configure mitmproxy with iOS.


## How to find IP address on mac

An easy way to find your laptop's IP address on macOS:

* Go to System Preferences
* Click on Network
* Look in Status table for IP address



***


If you want to read more, go to this [link](http://wiki.cacert.org/FAQ/ImportRootCert#Android_Phones_.26_Tablets)