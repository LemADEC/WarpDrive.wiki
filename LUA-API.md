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
warpdriveAirGenerator (no API)
warpdriveCamera
warpdriveChunkloader (not documented yet)
warpdriveCloakingCore
warpdriveEnanReactorCore
warpdriveEnanReactorLaser
warpdriveEnergyBank
warpdriveLaser (not documented yet)
warpdriveLaserTreefarm
warpdriveLift
warpdriveMiningLaser
warpdriveMonitor
warpdriveLaserMedium
warpdriveRadar
warpdriveShipController (not documented yet)
warpdriveShipCore
warpdriveShipScanner
warpdriveTransporter (not documented yet)
```

# Functional methods
The following table gives you which method is available for each block. You may refer to the [LUA methods page](LUA methods) for details.

Functional methods | Description | Machines
---- | ---- | ---- 
energy | Return the current and max energy | All energy blocks
_scan*_ | Create a schematic from a ship | Scanner
_fileName*_ | Return the schematic filename | Scanner
_deploy*_ | Build a ship from a schematic | Scanner
state | Return the current state of the machine | Mining laser, Laser tree farm, Scanner
start | Start a new operation | Mining laser, Laser tree farm
stop | Stop the current operation | Mining laser, Laser tree farm
laserMediumDirection | Returns medium direction | Mining laser, Laser tree farm
laserMediumCount | Returns number of medium connected | Mining laser, Laser tree farm
_isAssemblyValid*_ | Return whether cloaking multiblock is valid | Cloaking device
getResultsCount | Return the number of results | Radar
getResult | Return one of the result | Radar
active | Enable/disable the machine | Enantiomorphic reactor core
energy | Returns energy, max energy, energy rate | Enantiomorphic reactor core
instability | Returns the 4 instability values (100 is the point when the reactor explodes) | Enantiomorphic reactor core
release | Sets the reactor to output all energy or disables outputting of energy | Enantiomorphic reactor core
releaseRate | Releases at most that much energy per tick | Enantiomorphic reactor core
releaseAbove | Releases any energy above arg0 amount | Enantiomorphic reactor core
hasReactor | Returns true if the laser can see a reactor and false otherwise | Enantiomorphic reactor laser
side | Returns 0-3 depending on which side of the reactor its on | Enantiomorphic reactor laser
sendLaser | Sends a laser of that much energy to stabilize the reactor | Enantiomorphic reactor laser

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

# Legacy API
The following table gives you an idea on how the API evolved. Use it when you're upgrading your scripts.

## changed in 1.3.8
Machines | Legacy API | Current equivalent | Comment
---- | ---- | ---- | ---- 
Monitor, Camera | freq | videoChannel | Disambiguation of frequencies
Laser | camFreq | videoChannel | Disambiguation of frequencies
Laser | freq | beamFrequency | Disambiguation of frequencies
Laser | getFirstHit | getScanResult | It's a scanner, not a weapon
Transporter | energyCost | getEnergyRequired | Consistency with Ship controller
Enantiomorphic reactor laser | sendLaser | stabilize | Disambiguation of function
Radar | getResult | getResult | New return format to scan more than ships
Radar | scanRadius | radius, start | Separation to trigger start from redstone
All energy blocks | energy, getEnergyLevel | energy | General consistency
All laser blocks | getBoosterDXDZ | laserMediumDirection | General consistency
All | pos | position | General consistency
All | - | version | Support for API changes

## changed in 1.3.11
Machines | Legacy API | Current equivalent | Comment
---- | ---- | ---- | ---- 
Mining laser | isMining | state | General consistency
Mining laser | quarry | start, silktouch, onlyOres | State machine & accessibility
Mining laser | mine | start, silktouch, onlyOres | State machine & accessibility
Laser tree farm | leaves | breakLeaves | General consistency
Laser tree farm | treeTap | tapTrees | General consistency
Laser tree farm | silkTouchLeaves | silktouch | General consistency

## changed in 1.3.12
Machines | Legacy API | Current equivalent | Comment
---- | ---- | ---- | ---- | ---- 
All laser blocks | - | laserMediumCount | Added

## changed in 1.3.16
Machines | Legacy API | Current equivalent | Comment
---- | ---- | ---- | ---- | ---- 
Ship controller | - | getEnergyRequired | Added
Ship controller | - | getScanDelay | Added