Welcome to the tap wiki!

Potential Commands:

1. Speak: say "hello"
1. Open an App: open "/System/Applications/TextEdit.app"
1. reboot the mac: reboot
1. shutdown the mac: shutdown
1. Run an applescript: osascript  /path/to/applescript/volume.scpt
1. Run a shortcut: shortcuts run "shortcut name"
1. Call a web api: curl https://icanhazdadjoke.com/|say
1. Set the volume (applescript): set volume 10
1. Type stuff on keyboard (applescript):

 tell application "System Events"
      keystroke " " using command down
  	delay 1
 	keystroke "Profiles"
 	keystroke return
 end tell


1. Toggle dark mode (applescript):
tell application "System Events"
	tell appearance preferences
		set dark mode to not dark mode
	end tell
end tell

1. Soundboard with RFID tags
1. Homekit to turn off and on things
1. Open garage door
1. turn off router
1. accessiblity
1. Call API how much water 
1. timer on washer and dryer
1. Thermostat
1. Setup workspace (bunches)
1, pets and medications
1. datajar (arbitrary persistant data storage
1. asset intake
1. tailscale
1. nfctools
1. wifi://username:password@ssid
1. zapier automation
1. man pages x-man-pages
1. amazon buy again action
1. switch audio to home pod


WIFI:S:my_ssid;T:WPA;P:my_password;;
QR String to Join Wifi Network:
curl -d "text" qrcode.show
(or use Chrome SHARE:  3dots > Save and Share > Create QR Code) 

Shortcut to webpage and or run javascript to make your phone a nodejs server.
https://www.icloud.com/shortcuts/ccf4a611f14f407d8ef655fd145822ac