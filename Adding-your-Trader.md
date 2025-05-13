# Client
Adding a trader in game is very simple thanks to config files! All you have to do is copy the example `CustomTrader.json` and create a new config file under `InRaidTraders-Core/Configs`. All options available are documented here:

* `traderID`: This is simple; input your traders' ID here, this is how we fetch and add your trader as an interactable in game
* `traderName`: This is the name that will be used for localization on the server side
* `spawnChance`: This is the percent chance that the trader will appear in raid.
* `availableEverywhere`: This was requested specifically for Guiding Light, this lets your trader be available anywhere, using a keybind to open the dialog menu.
* `keybind`: This is a `UnityEngine.KeyCode` Enum value, these are found in the `UnityEngine.KeyCode.cs` file, or using this lookup [table](https://gist.github.com/Extremelyd1/4bcd495e21453ed9e1dffa27f6ba5f69).
* `location`: World position for the trader, places a interactable cube at this location in the world.
* `rotation`: World rotation for the trader, rotates the cube in the world.
* `scale`: World scale for the trader, changes the scale of the cube in the world.
* `map`: JSON array of maps, using internal values, of where the trader will be accessible, only applies if availableEverywhere is false.
* `DEBUG`: Realistically this will most likely be on for everyone, this enables the cube mesh renderer, currently all trader cubes are rendered because of a lack of trader interactables.

# Server

Setting up your trader localization is relatively simple as well. There are 15 different dialog options for traders, 4 greeting rotations, 1 farewell, 7 news options, asking for news button, trading button, and a quit button. Adding these is simple, and there is an example file available that matches to the client custom trader!
### NB! be VERY CAREFUL of the case of the trader name! The `Trading/Dialog` options use the exact match from the client `traderName`, but the `generic_greetings` and `generic_farewell` use a forced lowercase name. Make sure to just match the case according to the example and you will be okay.
Basically, copy the config in `InRaidTraders-Server/data/Locales/en/customtrader.json`, rename it to your own (the name of the files doesnt matter but for clarity you should probably name them the same), and change the dialog options to what you want your trader to say! if you want to add a config for other languages, just create a new folder under `InRaidTraders-Server/data/Locales/` with the ISO 639 language code, and put your config in there!
