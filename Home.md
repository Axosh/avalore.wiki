# Credits

This would have taken forever to do as an individual coder, so I need to make sure to give credit where it is due up front. I **heavily** leaned on a lot of existing open-source mods and libraries, in some cases lifting entire chunks of code from them:
* https://github.com/Elfansoer/dota-2-lua-abilities
* https://github.com/EarthSalamander42/dota_imba
* https://github.com/Pizzalol/SpellLibrary
* https://github.com/OpenAngelArena/oaa
* https://moddota.com/
* https://github.com/kritth/DotaLuaPublicLibrary
* https://github.com/dotabuff/d2vpk/tree/master/dota_pak01/scripts/game_sounds_heroes
* https://game-icons.net/

# How Do I Run This Addon?

If Dota2 is installed in the default location, then you'll want to put the contents of:
* `game` here: `C:\Program Files (x86)\Steam\steamapps\common\dota 2 beta\game\dota_addons\avalore`
* `content` here: `C:\Program Files (x86)\Steam\steamapps\common\dota 2 beta\content\dota_addons\avalore`

Install Dota2 Workshop Tools, then launch that. Then open:

`C:\Program Files (x86)\Steam\steamapps\common\dota 2 beta\content\dota_addons\avalore\maps\avalore.vmap`

in Hammer. You should be able to just run this out of the box without building.

# Where To Get Started with Dota2 Addons?

You'll want to load all the code up in some editor - personally I like using [Visual Studio Code](https://code.visualstudio.com/), but [Sublime Text](https://www.sublimetext.com/) is also popular. Within Visual Studio Code, I use a couple of extensions that help:
* [dota-reborn-code](https://marketplace.visualstudio.com/items?itemName=XavierCHN.dota-reborn-code) -- this gives you some intellisense about Dota API functions
* [Lua (Linter)](https://marketplace.visualstudio.com/items?itemName=sumneko.lua) -- one of the popular lua linters to help avoid stupid syntax mistakes

`addon_game_mode.lua` is going to be the basic starting point where the main game loop runs and everything gets setup/initialized.

Check out the [Valve Dota Dev Wiki](https://developer.valvesoftware.com/wiki/Dota_2_Workshop_Tools), particularly the [scripting api](https://developer.valvesoftware.com/wiki/Dota_2_Workshop_Tools/Scripting/API) to get a general idea of what functions are available.

## Other Useful Stuff

* [Creating a Dota Style Map](https://developer.valvesoftware.com/wiki/Dota_2_Workshop_Tools/Level_Design/Creating_A_Dota-Style_Map)
* [Dota2 Modding Subreddit](https://www.reddit.com/r/Dota2Modding/)
* [Dota2 Modding Discord](https://discord.gg/Mvn4gww)
* [Moddota](https://moddota.com/)

# This Project

## Framework Files

* addon_game_mode.lua -- primary game loop, initialization, etc.
* constants.lua -- constants to make values easily changeable throughout the code, and more searchable
* events.lua -- code for [dota engine events](https://developer.valvesoftware.com/wiki/Dota_2_Workshop_Tools/Scripting/Built-In_Engine_Events) that get registered in addon_game_mode.lua
* score.lua -- score object for keeping track of score, stats, etc.
* spawners.lua -- object for keeping track of spawners and handling custom spawning
* utility_functions.lua -- static functions for doing common tasks

## Specific Sections

* items
* modifiers
* game rounds logic
* npc txt files
* panorama & ui