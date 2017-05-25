Setting up your game with Luawerks is simple and easy! The workshop system should install the framework and needed assets for you. The following files of Luawerks are:

`./Scripts/Luawerks/**` : Luawerks source.

`./Scripts/Main.lua` : A replacement of the stock Main.lua that starts Luawerks.

`./Scripts/PrecacheList.txt` : A list of assets you wish to preload on startup.

`./Materials/error.* ` : Error material fall backs.

`./Models/error.mdl` : Error model fall back.

`./Sound/null.wav ` : A flat wave sound for the sound fall back.

If any of these files are missing, Luawerks may not behave correctly. If you wish to relocate these the fall backs, edit `./Scripts/Luawerks/Constants/AssetPaths.lua.`

# Pre-Cautions
## Map Names
Due to the how the command system works, maps **can not** have spaces in them or else they will not be able to load with the console input. Take this time to go over your Maps directory and use underscores or dashes to replace the spaces in the name.

## Camera
To ensure that all stock commands will work, for your player camera, replace your Camera:Create() call with CreateCamera().

**Change:** `self.camera = Camera:Create()`

**To:** `self.camera = CreateCamera()`
 
If you want to use a camera entity, make a script to set the camera to Luawerks by:
`SetCamera(self.entity)`

Failure to do this will not break your game or Luawerks, but will prevent commands like `fov` or `physics` from working!

To increase load times, by default garbage collection is paused then resumes when a map loads. This can cause a hang, then a crash after a warning message about a camera already existing. A simple fix is to be sure that the camera gets released with the entity by putting this in the `Release()` function.

`self.camera:Release()`

You'll still get the warning, but your game will continue to load the next map.

## Main.lua
It may be of interest to take a look at the Main.lua script. The script contains some globals of customization without modifing the source. You can change the window title, loading background, loading icon, toggle Steamworks and Toggle analytics. 

## Running your game
If you were to run your game by the executable, you'll be introduced by a black screen and will not have access to the console! However, if you run the game from the editor, it'll run the current map you have open; and will have access to the console This is because a flag is ticked when launched from the editor. To have your game auto run a map, uncomment this:

`--System:SetProperty("map","start")`

And replace _start_ with your map. Remember, no need to put in the directory or extension! 

# Conclusion
With that set, you're game should be ready to rock! Keep in-mind that we just went over how to implement Luawerks to a new project. So if your game is mid development, your mileage might vary!