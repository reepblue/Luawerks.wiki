The Action class (located at _Scripts/Luawerks/Functions/Actions.lua_) is how you can simplify the input actions of your game and allow end users change the controls to suit their preferences. They work the same as other settings; by the engine's property system.

## Creating A New Action

Example:
* `function Action:Jump()`
* `	if self.suspend==true then return false end`
* `	local key_jump = GetKeyInt(System:GetProperty("key_jump","space"))`
* `	return window:KeyHit(key_jump)`
* `end`

Creating a new action is simple. First you declare the function, in this case, we'll be making a command for jumping so we'll declare this function `Action:Jump()`

The first line checks the Action.suspend bool to make sure that nothing wants the player to have input. This is useful for menus, cut scenes or anytime you wish to freeze the player. 

Next line, we make a local variable to link the saved command to the value. `GetKeyInt()` is a function near the top of the file that turns our values into number members so the engine knows what we want. We check every time in case the value changed.

We then take that data, and use `window:KeyHit()` to return that value. If it is true, the player is has pressed the key or is pressing down, otherwise they're not. If you wanted movement or crouching, you'd use `window:KeyDown()` instead.

## Hooking Up To The Player

Simply put, instead of doing the usual `window:KeyHit()` or `window:KeyDown()` commands, you call your Action command in replacement. 

For Example, `if window:KeyHit(Key.E) then self:Use() end` can turn into `if Action:Use() then self:Use() end`. It'll work exactly the same, only that the input key isn't hard-coded!

## Hooking Up To The Options Menu

Open _Scripts/Luawerks/UI/Panels/OptionsMenu.lua_ to find the functionality of the Options Menu dialog box. Under the `CreateControlsTab()` function, you'll see a list, and the existing entry for the jump input.

* `y=y+buttonY+4`
* `Widget:Label("Jump:",20,y+c,200,16,panel)`
* `buttontxt = System:GetProperty("key_jump","space")`
* `self.panel.controls.jump = Widget:TextField(buttontxt,panel:GetClientSize().x-buttonX-indent,y,buttonX,buttonY,panel)`
* `self.panel.controls.jump:SetScript(widgetscript)`

And under `ApplyControls()` you'll see related code also:

`SetValue("key_jump",self.panel.controls.jump:GetText())`

And whatever is entered in that textbox will be saved to the action's property. It's important to keep the action's key value name consistent or else you'll run into issues.