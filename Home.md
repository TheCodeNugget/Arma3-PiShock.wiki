# *Arma 3 PiShock: Your Very Own Zeus Bolt*
![ArmA_3_Logo_Black_Transparent_SVG](https://github.com/TheCodeNugget/Arma3-PiShock/assets/95768094/70a30a46-9467-4a40-912b-121c5a4b9cd4)

## Documentation

### For Players

You'll need a PiShock and a PiShock Account available [here](https://pishock.com/#/)

Usage:
* [Setup and Usage](Setup-and-Usage)
* [Issues and Feature Requests](https://github.com/TheCodeNugget/Arma3-PiShock/issues)

Download:
 * [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3024239355)
 * [GitHub](https://github.com/TheCodeNugget/Arma3-PiShock/releases/latest)

### For Addon-makers

The primary intention of this mod is to integrate PiShocks to arma for local use. The In-game and Extension functions were written with that in mind. However, it is possible to trigger shocks remotely by using remoteExec. _**While measures were taken to ensure this only happens with the consent and permission of the receiving party, please do not rely explicitly on the code alone.**_

Remote Execution feature for the [callExtension](https://community.bistudio.com/wiki/callExtension) command will be disabled while this mod is active. While highly unlikely, this may cause problems with other mods that use extensions. If you come across such an extension, let me know so they can be added to a list.

You are allowed to download the binaries and use them in your own mods, as long as you properly attribute and credit me and link this github repository.

* [Functions Reference](Functions-Reference)
* [Extension Reference](Extension-Reference)
* [Requesting New Functions](Requesting-New-Functions)
* [Changelog](https://github.com/TheCodeNugget/Arma3-PiShock/releases)

## Known Issues
* CBA Keybindings and Settings require a mission to be initialized to function properly. You can achieve this by opening up the editor.
* Binding Multiple PiShock Commands to the same eventhandler will cause only one to execute.
* The mod is not whitelisted by battleeye at this time, launch the game with BattlEye turned **off**.