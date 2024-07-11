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
