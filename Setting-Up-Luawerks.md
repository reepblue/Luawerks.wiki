Setting up your game with Luawerks is simple and easy! The workshop system should install the framework and needed assets for you. The following files of Luawerks are:

`./Scripts/Luawerks/**` : Luawerks source.

`./Scripts/Main.lua` : A replacement of the stock Main.lua that starts Luawerks.

`./Scripts/PrecacheList.txt` : A list of assets you wish to preload on startup.

`./Materials/error.* ` : Error material fall backs.

`./Models/error.mdl` : Error model fall back.

`./Sound/null.wav ` : A flat wave sound for the sound fall back.

If any of these files are missing, Luawerks may not behave correctly. If you wish to relocate these the fall backs, edit `Scripts/Luawerks/Constants/AssetPaths.lua.`