# Introduction
Most machines in the mod are provided 'as is' with a limited user interface. It's up to you to program and interconnect them to make the most of it. To this effect, an extensive API is provided for use in your ComputerCraft or OpenComputers LUA scripts.

# Generalities
Basic programs are provided with most blocks, they're usually more up-to-date than this wiki, so you might want to start there.
As a server/modpack owner, you may disable the default scripts and provide them through other means like a floppy, check the mod's configuration.

**Warning:** most of the API is subject to change due to its general inconsistency.

# Method per block matrix
The following table gives you which method is available for each block:

Method | Description | Blocks
---- | ---- | ---- 
getEnergyLevel | Return the current energy status | All energy blocks
scan | Create a schematic from a ship | Scanner
fileName | Return the schematic filename | Scanner
deploy | Build a ship from a schematic | Scanner
state | Return the current state of the machine | Mining laser, Laser tree farm, Scanner
mine | Starts mining | Mining laser
start | Start a new operation | Laser tree farm
stop | Stops the current operation | Mining laser, Laser tree farm
isMining | Return whether mining is ongoing | Mining laser, Laser tree farm
quarry | Stars mining | Mining laser
offset | Defines a mining offset | Mining laser


## getEnergyLevel()
Returns the current energy level and energy capacity of the blocks. The returned value is returned in EU.

```lua
current, capacity = xxx.getEnergyLevel()
```

## start()
Starts the operation.

```lua
success, message = xxx.start()
```
- message might be nil, depending on the machine

## stop()
Stops the current operation.

```lua
xxx.stop()
```

## scan()
Starts scanning a ship. You need to perfectly align its Ship core with the scanner first.
```lua
success, index, message = xxx.scan()
```
- success is a boolean, true means the scan as started, false invites you to check the message
- index is an number, 0 for already scanning, 1 for missing ship core, 2 for not enough power, 3 for success

## fileName()
Returns the schematic filename for later usage with the deploy() method.

Schematics are saved on the server. Exact location is defined in the mod's configuration file.
```lua
success, filename = xxx.fileName()
```
- success is a boolean, false means the filename is actually an error message you want to read


## deploy()
Start building a ship from the provided schematic at the given coordinates.
```lua
index, message = xxx.deploy(fileName, offsetX, offsetY, offsetZ)
```
- fileName is the schematic to use, as provided during the initial scan
- offsetX/Y/Z is the relative coordinate of the new ship core relative to the scanner block


## state()
For a scanner:
```lua
isActive, stateKeyString, currentIndex, totalCount = scanner.state()
```
- isActive is true when a scan or deployment is ongoing
- stateKeyString is "IDLE", "Scanning" or "Deploying"
- currentIndex and totalCount reports the progress on current deployment, 0 otherwise

For a mining laser:
```lua
statusString, energyLevel, currentLayer, mined, totalCount = miner.state()
```
- statusString is a humanly readable status of the mining laser
- mined and totalCount gives the progression on currentLayer Y level

For a laser tree farm:
```lua
statusString, xSize, zSize, energyLevel, totalHarvested
```
- statusString is a humanly readable status of the machine

## mine()
Starts mining ores from previously defined offset (default is just below the mining laser). This will fails is mining is already ongoing.
```lua
success = miner.mine()

success = miner.mine(true)
```
- if any argument is passed, and configuration allows, silktouch will be enabled

## quarry()
Starts mining all blocks from previously defined offset (default is just below the mining laser). This will fails is mining is already ongoing.
```lua
success = miner.quarry()

success = miner.quarry(true)
```
- if any argument is passed, and configuration allows, silktouch will be enabled

# properties
For sake of simplicity, we won't go in details of the below methods used to get or set machines properties.
- When no argument is passed, the method returns the current value.
- When a valid argument is passed, the property is changed and the new value is returned. The returned value takes into account any rounding or truncation that was applied to it. For example, if you pass a floating value but the property is integral, the return value will differ from the argument.
- When an invalid argument is passed, the property remains unchanged and it's current value is returned. No error will be reported.

In most cases, changing a property will not affect an ongoing operation.

## offset
Type: Number  
Default value: 1  
Range: 1 to 255

Get/set a new offset from where to start mining.

This will not affect the current mining layer.

## area
Type: Number, Number  
Default value: 8, 8  
Range: 3 to 16, 3 to 16

Get/set an working radius for the machine.
Passing a single number will assume a square shape.
```lua
xRadius, zRadius = farm.radius(newRadiusX, newRadiusZ)

xRadius, zRadius = farm.radius(newRadius)
```

This will affect any ongoing activity, use at your own risk!

## treeTap, leaves and silktouchLeaves
Type: boolean  

Get/set a Laser tree farm option.

This will affect an ongoing activity, use at your own risk!
