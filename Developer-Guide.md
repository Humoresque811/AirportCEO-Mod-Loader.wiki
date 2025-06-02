This is a guide to developing plugins and using the Mod Loader's systems.

# Overall Introduction
The AirportCEO Mod Loader has two main uses, one is loading mods into the game, and the second is providing utilities that make certain things many mods need to do easier, and centralized.

# Temporary Documentation
I'm really busy, so here is some temporary documentation on the most important Mod Loader Utils:

- **/WorkshopUtils/WorkshopUtils.cs**  Register with the name of the subfolder you want, and then a callback that has an argument that will be the path to that subfolder
- **/WatermarkUtils/WatermarkUtils** Register with a WatermarkInfo struct. not abreviated means on a separate line (unstabler mods), abreviated means shorter, on same line as other watermarks, use an acronym. 
- **/SaveLoadUtils/EventDispatcher** Each event triggers when youd expect, you can subscribe. Always provides instance of SaveLoadGameDataController, but you can discard
- **/SaveLoadUtils/SaveLoadUtils** This is the big boy! See below

  - *RegisterSave*: takes a json file name and a func that returns the string that you want saved. This will be auto called when needed
  - *RegisterLoad*: takes a json file name that you will want to get - this is preparatory only and is required since you might want the data after the load stuff has ran
  - *TryGetJSONFile*: way to retrive the json file you wanted, just call it and you should get your string save data back. Takes the name that should be the same as fed to RegisterLoad, and the out content

- **/Core/DialogUtils** One option here that you need to use, *QueueDialog*. It will put the dialog in a queue that is shown to the player one by one, allowing multiple things to be shown in succession (currently only the most recent dialog will be shown). Does not support questions
- **/Core/ExcpetionUtils** One option here, *ProccessException*. It'll give you a clean `Error: [Messsage], [InnerMessage]. Additional Info: [line], [column], [method], [file]`. Of these **line column and file DO NOT** show up when not on a debug build of the game