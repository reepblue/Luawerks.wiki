Luawerks as built in systems for additionally handling assets. They are not required, but you may want to consider using them if you're starting fresh!


# Precaching
Precaching can be used to load an asset into memory for later use. This is best used with models as loading them during game time can cause a lag spike. 

Open PrecaheList.lua and place the path of the asset you wish to preload. It should be noted that you should precached things like viewmodels, bullets, or anything that might want to spawn in real time. All assets go into a "Junkyard" and these assets stay in memory until the app closes. 

It's worth noting that for 95% of things, you're best off instancing and object during a scripts Start function. Precaching should be used with care, or else you'll have a bunch of garbage taking up memory.

# Safe Loading
With the stand alone engine, if you were to load a texture, sound or any other asset, and it's missing or the path is incorrect, your game will do a hard crash. With Luawerks, we can safely load assets. If it's missing, or you mistyped a path, the app will ignore it, and use the fallback asset instead.

The functions are:
`LoadTexture(path)  `
`LoadMaterial(path)  `
`LoadSound(path) ` 
`LoadPrefab(path)`  

And you can use these functions like:

`self.myasset = LoadTexture("mytexture.tex")`