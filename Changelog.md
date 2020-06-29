Mod Download: https://www.curseforge.com/minecraft/mc-mods/warpdrive/files

Changelog (Top is most recent, each build is separated by a line just like the following)
***

This is the WarpDrive mod itself.
You might need to delete your WarpDrive configuration folder to benefit from all the fixes!
 
This is a RELEASE version by LemADEC for Minecraft 1.12.2.
 
There's no separate core mod, it's all integrated in a single file.
There's no compatibility with any alpha version.
 
To use RF or EU, you need either RedstoneFlux, IC2, or GTCE.
 
To move your ship, you need either CC:Tweaked or OpenComputer, scripts are preloaded.
ComputerCraft has outstanding issues, use CC:Tweaked instead!
 
Many mods are supported, list is too long to put here :).
 
Notable changes from 1.5.12 all by LemADEC unless otherwise stated:

Added Patchouli book, first chapter for now
Added a biometric scanner so players can identify themselves
Added environmental sensor to read local time and weather prediction
Added speaker sending messages to local players including an anti-spam
Added virtual assistants listening to public chat messages in proximity
Added experimental NPC & seat entities (dev only)
Updated zh_cn.lang (#429) by scikirbypoke
Updated IC2 lib to 2.8.188
Updated ICBM compatibility to 1.12.2-4.0+
Updated TechGuns compatibility to 1.12.2
Updated default celestial map to support Galacticraft & ExtraPlanets
Updated gradle scriptFixed #404 IC2 energy only flowing in the overworld
Removed dmodoomsirius maven dependency in favor of Curse
Removed legacy support for abandoned mods
Improved blocks' UUID handling
Improved chunk handler, hopefully fixing air simulation lag
Improved console log when reactor multiblock is only partially loaded
Improved coremod transformation logs for developpers
Improved default configuration for HUD mods & MPS helmet
Improved jammed particles visibility (increased duration)
Improved log message upon reactor explosion
Improved recipes for energy progression in reactor, cloak & radar cores
Improved usability of redstone torch when enabling or disabling machines
Improved weapon controller texture
Fixed #413 Galacticraft oxygen remaining active within our celestial map
Fixed CC LUA crash in warpdriveCommons upon redstone event
Fixed Galacticraft disabling low gravity in WarpDrive dimensions
Fixed IC2 overvoltage explosion not causing fire
Fixed LUA common library crashing when passing an empty status
Fixed Remote ship controller reporting own instead of remote properties
Fixed Zero Point Module support for IC2 EU
Fixed atomic recipes never returning any electromagnetic cell container
Fixed boss bar still rendering in camera view
Fixed crash when threaded world generation breaks blocks
Fixed crash when trying to take off from an undefined planet
Fixed empty log in jump sequence
Fixed empty message in LUA getEnergyRequired, getUpgrades
Fixed entity landing on a virtual celestial object sends to the DIM0
Fixed fence shouldn't be connecting with air blocks
Fixed force field roll parameter jumping by 180 deg when set or reloaded
Fixed incorrect bed command message to affected players
Fixed internal LUA exception when LHC assembly is invalid
Fixed invalid guide message when ship mass is too low for hyperdrive
Fixed lag spikes due to assets presence checks when loading chunks
Fixed ship snag effect killing all onboard players
Fixed spectator mode support in force field and breathing modules
Fixed textures names to be lowercase
Fixed/improved jammed particles positions for injector/tree farm
Known limitations:
Camouflage is partially supported.
Space rendering is work in progress (increase chunks rendering to see planets).
Chisel&Bits won't turn with your ship. Use LittleTiles instead!
When jumping with large ships, collision will 'stall' the server and disconnect all clients. Large means more than 20000 blocks on a decent server.