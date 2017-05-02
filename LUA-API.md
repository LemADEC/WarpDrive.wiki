# Introduction
Most machines in the mod are provided 'as is' with a limited user interface. It's up to you to program and interconnect them to make the most of it. To this effect, an extensive API is provided for use in your ComputerCraft or OpenComputers LUA scripts.

# Generalities
Basic programs are provided with most blocks, they're usually more up-to-date than this wiki, so you might want to start there.
As a server/modpack owner, you may disable the default scripts and provide them through other means like a floppy, check the mod's configuration.

**Warning:** method and properties written in _italic*_ are deprecated and subject to change.

# Peripheral names

All machine names on the network are prefix with the mod name 'warpdrive'.
Here's a non-exhaustive list of those names:
```
warpdriveAccelerator
warpdriveAcceleratorControlPoint
warpdriveAirGenerator
warpdriveCamera
warpdriveChunkloader (not documented yet)
warpdriveCloakingCore
warpdriveEnanReactorCore
warpdriveEnanReactorLaser
warpdriveEnergyBank
warpdriveForceFieldProjector
warpdriveForceFieldRelay
warpdriveLaser (not documented yet)
warpdriveLaserCamera
warpdriveLaserTreeFarm
warpdriveLift
warpdriveMiningLaser
warpdriveMonitor
warpdriveLaserMedium
warpdriveParticlesInjector
warpdriveRadar
warpdriveShipController (not documented yet)
warpdriveShipCore
warpdriveShipScanner
warpdriveTransporter
warpdriveWeaponController (no API)
```

# Functional methods
The following table gives you which method is available for each block. You may refer to the [LUA methods page](LUA methods) for details.

Functional methods | Description | Machines
---- | ---- | ---- 
energy | Return the current and max energy | All energy blocks
state | Return the current state of the machine | Mining laser, Laser tree farm, Scanner
start | Start a new operation | Mining laser, Laser tree farm
stop | Stop the current operation | Mining laser, Laser tree farm
laserMediumDirection | Returns medium direction | Mining laser, Laser tree farm
laserMediumCount | Returns number of medium connected | Mining laser, Laser tree farm
_isAssemblyValid*_ | Return whether cloaking multiblock is valid | Cloaking device
getResultsCount | Return the number of results | Radar
getResult | Return one of the result | Radar
energy | Returns energy, max energy, energy rate | Enantiomorphic reactor core
instability | Returns the 4 instability values (100 is the point when the reactor explodes) | Enantiomorphic reactor core
release | Sets the reactor to output all energy or disables outputting of energy | Enantiomorphic reactor core
releaseRate | Releases at most that much energy per tick | Enantiomorphic reactor core
releaseAbove | Releases any energy above arg0 amount | Enantiomorphic reactor core
hasReactor | Returns true if the laser can see a reactor and false otherwise | Enantiomorphic reactor laser
side | Returns 0-3 depending on which side of the reactor its on | Enantiomorphic reactor laser
sendLaser | Sends a laser of that much energy to stabilize the reactor | Enantiomorphic reactor laser
_scan*_ | Create a schematic from a ship | Scanner
_fileName*_ | Return the schematic filename | Scanner
_deploy*_ | Build a ship from a schematic | Scanner

# Get/set methods (pseudo-properties)
The following table gives you which property get/set methods are available for each block. You may refer to the [LUA properties page](LUA properties) for details.

Get/set method | Type | Default value | Range | Machines
---- | ---- | ---- | ---- | ---- 
enable | boolean | false | - | Cloaking core
offset | Number | 1 | 1 to 255 | Mining laser
radius | Number x Number | 8 x 8 | 3 to 16 | Laser tree farm
tapTrees | boolean | false | - | Laser tree farm
breakLeaves | boolean | false | - | Laser tree farm
silktouch | boolean | false | - | Laser tree farm
tier | Number | 1 | 1 or 2 | Cloaking core
videoChannel | Number | -1 | ±INF | Camera, Monitor
mode | String | redstone | up, down, redstone | Lift
active | boolean | true | Enable/disable the machine | Enantiomorphic reactor core

# Tips and tricks
When writing LUA code, remember to use the interactive console to test code snippets. From the console, you can print values from variables and function call return with print() or = (only with OpenComputers), like so:
```lua
lua
x = 3.14159
print(x)      -- works with ComputerCraft and OpenComputers
=x            -- works only with OpenComputers
```

LUA doesn't natively support printing objects like arrays.  
With ComputerCraft you can use the [rPrint method](https://gist.github.com/stuby/5445834#file-rprint-lua), like so:
```lua
lua
function rPrint(s, l, i) l = (l) or 100; i = i or ""; if (l<1) then print "ERROR: Item limit reached."; return l-1 end; local ts = type(s); if (ts ~= "table") then print (i,ts,s); return l-1 end print (i,ts); for k,v in pairs(s) do l = rPrint(v, l, i.."\t["..tostring(k).."]"); if (l < 0) then break end end return l; end
x = {1, 2, 3, {a=5, b=6}}
rPrint(x)
```

With OpenComputers you can use the [inspect method](https://github.com/kikito/inspect.lua), like so:
```lua
lua
local inspect = require("inspect")
x = {1, 2, 3, {a=5, b=6}}
=x
=inspect(x)
print(inspect(x))
```