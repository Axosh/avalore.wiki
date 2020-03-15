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

# This Project

