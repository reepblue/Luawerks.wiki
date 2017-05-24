The console is the main motive behind why Luawerks exists! This article is gonna go over how to use the console in the application and code.

## Opening the Console.
The console will only open if:
1. The game is launched from the editor.
2. If the app is launched with -dev a shortcut, batch script or bash script.

If none of those cases are set, you'll be locked out of the console. 

It launch the console, press the tilde key (`) or slash (/) to open it. 

## Default commands
Luawerks comes with commands out of the box for adjusting settings. These can be entered in the textbox at the bottom.

`allowfullscreenfromeditor (bool)` When enabled, Luawerks will no longer force windowed mode when launching from the editor.

`center (bool)` Centers the window on the client's screen when true.

`clear (void)` Clears the console.

`forcenativeres (bool)` When disabled, the app will no longer auto adjust to the clients screen when fullscreen.

`fov (number)` Changes the camera's fov. (Make sure you've set your camera!)

`framecap (number)` Locks the framecap when vsync is disabled. (Default is 0)

`fullscreen (bool)` Toggles fullscreen mode. 

`help (void)` Lists all the concommands in the console.

`lightquality (number)` Changes the light quality.

`map (string)` Loads a map.

`multisample (number)` Changes MSAA.

`pause (void)` Pauses the app. Pretty much calls Time:Pause()

`print (string)` Prints a string to the console.

`terrainquality (number)` Changes the terrain quality.

`tessellation (number)` Changes tessellation quality.

`texturequality(number)` Changes texture quality. (Lower is better)

`screenwidth (number)` Sets the window's width.

`screenheight (number)` Sets the window's height.

`set (string)` Force set a system property.

`resume (void)` Resumes the app.

`quit (void)` Quits the application

`waterquality(number)` Changes the water quality.

`vsync (bool)` Toggles vsyncing. 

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

## Conclusion
The console is a powerful tool that allows you to access your code in real time. Don't forget you can also call the commands normally! 

