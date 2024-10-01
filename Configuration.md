In general, most settings are fine as is, and should only be tweaked if you are trying to balance against other mods, or just really dislike the current balance.

# Changeable via Config File

## simpleores-startup.toml
* Should mod loot be added to chests? true or false.
* show test bucket? Normally false, this exists for testing new bucket textures.
* Armor stats - shouldn't need changing by the average user.
* Weapon/Tool stats - shouldn't need changing by the average user.
* Copper Bucket parameters: allow milking?, melting temperature (default 1000 means lava melts it), burn user temperature (disabled)

## simpleores-client.toml
* scaled zoom when drawing mythril bow
* scaled zoom when drawing onyx bow 

# Changeable via Data Packs

* Ore generation - all my ores are added [via standard biome_modifier JSONs](https://docs.neoforged.net/docs/worldgen/biomemodifier), and can be modified by same.
* Mod items in Chests - turned on or off via config file, but _what_ is in the chests can be modified by data pack.
* Recipes - for quite some time, all recipes have been data packs.

# Changeable by Resource Packs

* Textures - I am not a texture artist, and my texture artists are friends/volunteers who work on what interests them. If you would like to see different textures, you can (a) create your own, or (b) ask nicely and I'll pass it on to my texture artist friends.  
* Languages - If you want to compose a language JSON for your favorite languages, I'll add it to the project. 
