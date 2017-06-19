Setting up your game with Luawerks is simple and easy! The workshop system should install the framework and needed assets for you. The following files of Luawerks are:

`./Scripts/Luawerks/**` : Luawerks source.

`./Scripts/Main.lua` : A replacement of the stock Main.lua that starts Luawerks.

`./Scripts/PrecacheList.txt` : A list of assets you wish to preload on startup.

`./Materials/error.* ` : Error material fall backs.

`./Models/error.mdl` : Error model fall back.

`./Sound/null.wav ` : A flat wave sound for the sound fall back.

If any of these files are missing, Luawerks may not behave correctly. If you wish to relocate these the fall backs, edit `./Scripts/Luawerks/Constants/AssetPaths.lua.`

# Some insight

## Main.lua
It may be of interest to take a look at the Main.lua script. The script contains some globals of customization without modifing the source. You can change the window title, loading background, loading icon, toggle Steamworks and Toggle analytics. 

## Running your game
If you were to run your game by the executable, you'll be introduced by a stretched Leadwerks logo and a main menu. The console will not be accessible unless you are:
* Running from the editor;
* had set `console` to 1;
* or in debug mode.
 
For fast access, the start map (The first map you want your players to play) is in a global value called `startmap` located in the main script. The _NEW GAME_ button uses that variable to load the map.

To have your game auto run a map, uncomment this line:

`--LoadMap(startmap)` 

And replace _start_ with your map. Remember, no need to put in the directory or extension! 

# Conclusion
With that set, you're game should be ready to rock! Keep in-mind that we just went over how to implement Luawerks to a new project. So if your game is mid development, your mileage might vary!