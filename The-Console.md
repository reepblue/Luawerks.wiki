The console is the main motive behind why Luawerks exists! This article is gonna go over how to use the console in the application and code.

## Opening the Console.
The console will only open if:
1. The game is launched from the editor.
2. If the app is launched with -devmode or -console with a shortcut, batch script or bash script.
3. If the app is in debug mode.

If none of those cases are set, you'll be locked out of the console. 

It launch the console, press the tilde key (~) to open it. If you don't have a tilde key, replace edit the `Action:ToggleConsole()` function.

## Default commands
Luawerks comes with commands out of the box for adjusting settings. These can be entered in the textbox at the bottom.

`antialias (number)` Changes MSAA.

`anistotropicfilter` Set the Anistotropic Filter for textures.

`center (bool)` Centers the window on the client's screen when true.

`disconnect (void)` Quits out of a map.

`fog_enable (bool)` Toggles the fog shader.

`fog_range (number, number)` Sets the range of the fog.

`fog_angle (number, number)` Sets the angle of the fog.

`fog_color (number, number, number, number)` Sets the color of the fog.

`fov (number)` Changes the camera's fov. (Make sure you've set your camera!)

`framecap (number)` Locks the framecap when _vertical sync_ is disabled. (Default is 0)

`fullscreen (bool)` Toggles fullscreen mode. 

`help (void)` Lists all the concommands in the console.

`lightquality (number)` Changes the light quality.

`map (string)` Loads a map.

`pause (void)` Pauses the app. Pretty much calls Time:Pause()

`physics (bool)` Toggles physics drawing mode.

`quit (void)` Quits the application

`resume (void)` Resumes the app.

`restart (void)` Reloads the current map.

`set (number,number)` Sets a system property.

`screenwidth (number)` Sets the window's width.

`screenheight (number)` Sets the window's height.

`stats (number)` Displays Stats. (0-2)

`tessellation (number)` Changes tessellation quality.

`texturedetail (number)` Changes the texture quality.

`terrainquality (number)` Changes the terrain quality.

`waterquality(number)` Changes the water quality.

`verticalsync (bool)` Toggles vsyncing. 


## Writing to the console
Instead of using System:Print(), you can write to the console and log by using Msg() instead:

`Msg("Hello World!")` 

You can also print only if the app is in developer mode:

`DevMsg("Hello Developer!")`

And you can print errors and warnings:

`ErrorMsg("I'm an Error!")`
`WarnMsg("I'm a Warning!")`

## Making your own console commands

Making your own command functions is pretty straight forward.

`function ConCommand_MyCommand()` 
`Msg("This is my command!")` 
`end` 
`LSystem:RegisterConCommand("my_command",ConCommand_MyCommand)`

You can also register commands within functions/classes:

`LSystem:RegisterConCommand("player_kill", function()`
`self:Kill()`
`end)`

## Paging Through The History
You can access previous entered commands by now hitting the Up and Down arrows. _This was PageUp and PageDown in previous versions. _

## Conclusion
The console is a powerful tool that allows you to access your code in real time. Don't forget you can also call the commands normally! 