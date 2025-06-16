Welcome to the AirportCEO Mod Loader wiki! This page is a user guide. Please refer to the Developer Guide for info on plugin development

# Introduction
The AirportCEO Mod Loader aims to improve ACEO Modding by moving it to [BepInEx](https://github.com/BepInEx/BepInEx), an open-source mod loading system, and the Steam Workshop (But it is not required to use the Steam Workshop). It will (hopefully) be the home of Airport CEO modding for the years to come.

The AirportCEO Mod Loader is incompatible with UMF systems (see uninstallation instructions directly below this). Things like airline mods and Custom Buildables items/floors/tileables work with both systems, but you should have either the Mod Loader installed with Mod Loader mods, or UMF installed with UMF mods.

# Coming from UMF?
**THIS IS IMPORTANT:** For users coming from UMF, please uninstall UMF and verify your game files to make sure no artifacts remain! To do this:
1. Open Exe folder (Steam > Right-click on the game in the left column of games > Properties > Installed Files > Browse)
2. Go to the folder > UModFramework (or similar) > Run Uninstall.exe
3. Click Steam > Right-click on the game in the left column of games > Properties > Installed Files > Verify Integrity of Game Files

Note: If step 2 doesn't work, simply remove the UMF and Airport CEO_Data folder, and then continue with step #3

# Installation
The installation process may look different depending on your OS and where you got Airport CEO from. However, this system should work for everyone regardless of system.

**Functionality of automatic update systems**
| ACEO Purchase Location | Windows | Mac              |
| :--------------------: | :---:   | :--------------: |
| Steam                  | Full    | Full (Untested)  |
| GOG/Epic               | Manual  | Manual           |

## Windows Steam Installation

### Windows Steam Installation Video
There is a video that shows how to install the Mod Loader for Windows Steam Users available here: https://www.youtube.com/watch?v=CFvX1MEKjPE

### Windows Steam Installation Instructions
1. Download the latest Windows-Steam version from [releases](https://github.com/Humoresque811/AirportCEO-Mod-Loader/releases/)
2. Extract the contents of this ZIP into the Airport CEO exe folder. (This is generally located at `C:\Program Files (x86)\Steam\steamapps\common\Airport CEO`, but can be found by going to Steam > Right click on the game in the left column of games > Properties > Installed Files > Browse)

(Your ACEO folder should look like this upon "installation")

![image](https://github.com/Humoresque811/AirportCEO-Mod-Loader/assets/119821617/a367e596-a8e8-46ea-bf20-d6b2b78391b3)

3. Go to the Steam Workshop and subscribe to the [AirportCEO Mod Loader item](https://steamcommunity.com/sharedfiles/filedetails/?id=3109136766).
4. You can now use any Code Based Mod by subscribing to it on the Steam Workshop (Thats all you have to do!), or by manually downloading a DLL of a mod and dragging it into `[EXE Path] > BepInEx > Plugins` (this folder is only created after the game is run once.)

## Windows Steam Deck Installation
To install on the Steam Deck, follow the Windows-Steam Installation. Then, follow step #5:
5. Add the line `WINEDLLOVERRIDES="winhttp.dll=n,b" %command%` to the launch options [Right-click on Airport CEO in the left column > Properties > General]

## Windows Non-Steam Installation
1. Download the latest Windows-Other version from [releases](https://github.com/Humoresque811/AirportCEO-Mod-Loader/releases/)
2. Extract the contents of this ZIP into the Airport CEO exe folder. It could be in a lot of different places depending on where you installed it. You can search for AirportCEO.exe if you can't find it.
3. For any additional mods that you want, go to their respective forum or Github pages and download the `[NameHere].dll` file. Then go to your exe folder > BepInEx > Plugins and drop it in there with the other DLLs. You are responsible for updating your mods and the mod loader components themselves.

## Mac Steam Installation
Installing on Mac is a bit complicated... This will require more steps.
1. Download the latest Mac-Steam version from [releases](https://github.com/Humoresque811/AirportCEO-Mod-Loader/releases/)
2. Extract the contents into the folder where Airport CEO.app is located (can be found by going to Steam > Right click on the game in the left column of games > Properties > Installed Files > Browse)
3. Open the `doorstop_libs` folder, and try to open `libdoorstop_x86.dylib` and `libdoorstop_x64.dylib` (both), but you will get an error message when you open them (no verified publisher).
4. Go into Settings, scroll down to data protection & security, scroll down until the security part, and you will find those two “apps”. Click on open anyway.
5. Right-click on the Airport CEO folder and click on New Terminal at Folder to open a new terminal there.
6. On that terminal, first run `chmod u+x run_bepinex.sh` to allow the script to run, then run BepInEx for the first time with `./run_bepinex.sh`. Don't close the terminal window, you'll need it in step #7
7. To make Steam run using BepInEx, you need to do a final step. Run `pwd` in the terminal window, and it will print the game's full path, which you should copy. Then go to Steam, right-click on Airport CEO in the left column, then go to properties. You should be on the general tab, and then under "launch options" and precisely type in `"<PWD>/run_bepinex.sh" %command%` **where \<PWD\> is the path you copied earlier** (The final result might look something like `"/Users/[name here]/Library/Application Support/Steam/steamapps/common/Airport CEO/run_bepinex.sh" %command%`). You may have to run the game through Steam once before it launches. This is normal
8. Subscribe to the [AirportCEO Mod Loader item](https://steamcommunity.com/sharedfiles/filedetails/?id=3109136766) on the Steam Workshop
9. You can now use any Code Based Mod by subscribing to it on the Steam Workshop (Thats all you have to do!), or by manually downloading a DLL of a mod and dragging it into `[APP Path] > BepInEx > Plugins` (this folder is only created after the game is run once.)

## Mac Other Installation
Use the same instructions as above, but download the Mac-Other version from releases in step #1. Also, skip steps #7-8.
For any additional mods that you want, go to their respective forum or Github pages and download the [NameHere].dll file. Then go to your app folder > BepInEx > Plugins and drop it in there with the other DLLs. You are responsible for updating your mods and the mod loader components themselves.

# Uninstallation
If you wish to uninstall the mod loader entirely, unsubscribe to all mods on steam. Then go to the EXE directory and delete the folders called:
* BepInEx
* BepInEx_Shim_Backup
* doorstop_libs

and the files called

* winhttp.dll
* doorstop_config.ini
* blacklist.txt
* changelog.txt
* run_bepinex.sh

Note: Not all of these files/folders may exist. That is normal! (Some are mac specific, some are windows specific).

Then Click Steam > Right-click on the game in the left column of games > Properties > Installed Files > Verify Integrity of Game Files