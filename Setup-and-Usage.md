# Requirements
You will need the following.
1. A PiShock and a PiShock Account available [here](https://pishock.com/#/) from which you'll need:
   * Your PiShock Username.
   * Sharecode for the shocker you want to use.
   * API Key generated from your account.

2. Latest release of CBA_A3 for Arma 3. You can get this from:
   * [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=450814997&searchtext=CBA_A3)
   * [Github Repository](https://github.com/CBATeam/CBA_A3/releases/latest)

3. Latest release of A3PiShock. You can get this from:
   * [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3024239355)
   * [Github Repository](https://github.com/TheCodeNugget/Arma3-PiShock/releases/latest)

# Settings
## Known Issues
* CBA Keybindings and Settings require a mission to be initialized to function properly. You can achieve this by opening up the editor.
* Binding Multiple PiShock Commands to the same eventhandler will cause only one to execute.

## Editing Settings
**_While editing settings do so on the Server Tab, these will be your client settings when joining servers._**

## 1. PiShock Settings
![20230823171022_1](https://github.com/TheCodeNugget/Arma3-PiShock/assets/95768094/fca8a6b1-4ddb-4e44-bd14-a67daafbdbeb)
Setting                                | Description
-------------------------------------- | --------------------------------------
Enabled on Start                       | Enables PiShock on mission start (Killswitch)
Allow remote commands                  | Allows other players or the server to send shock commands
PiShock Username                       | Your PiShock.com Username.
PiShock Sharecode                      | Sharecode generated on PiShock.com.
API KEY                                | API Key generated on PiShock.com Can be found in the Account section of the website.
Global Cooldown                        | Cooldown between all actions.

## 2. Shock Settings
![20230823172000_1](https://github.com/TheCodeNugget/Arma3-PiShock/assets/95768094/d0402272-3787-4e4f-b806-bf3be5f0d3e3)
Setting                                | Description
-------------------------------------- | --------------------------------------
Enabled on Start                       | Enables Shock on mission start.
Event Handler                          | Event Handler for shocking.
Shock Intensity                        | Intensity of the shock.
Shock Duration                         | Duration of the shock.
Shock Cooldown                         | Cooldown between shocks.

## 3. Vibration Settings
![20230823172002_1](https://github.com/TheCodeNugget/Arma3-PiShock/assets/95768094/723ebc25-874c-4b54-8c0f-52f64c3138aa)
Setting                                | Description
-------------------------------------- | --------------------------------------
Enabled on Start                       | Enables Vibration on mission start.
Event Handler                          | Event Handler for Vibration.
Shock Intensity                        | Intensity of the Vibration.
Shock Duration                         | Duration of the Vibration.
Shock Cooldown                         | Cooldown between Vibrations.

## 4. Beep Settings
![20230823172005_1](https://github.com/TheCodeNugget/Arma3-PiShock/assets/95768094/6c4fb8b2-cdeb-4112-8a2c-4fb4f3087b27)
Setting                                | Description
-------------------------------------- | --------------------------------------
Enabled on Start                       | Enables Shock on mission start.
Event Handler                          | Event Handler for shocking.
Shock Intensity                        | Intensity of the shock.
Shock Duration                         | Duration of the shock.
Shock Cooldown                         | Cooldown between shocks.
Display Responses                      | Displays responses from PiShock API.

# Available Event Handlers
Event Handler                          | Activation
-------------------------------------- | --------------------------------------
Hit                                    | Getting Hit.
IncomingMissile                        | When a locked-on missile is launched at your vehicle.
Killed                                 | Dying.
Suppressed                             | Getting Suppressed.
Fired                                  | Firing your weapon.

# Keybinds
Keybinds can be accessed over CBA
Options > Controls > Configure Addons > Addon: Arma 3 PiShock