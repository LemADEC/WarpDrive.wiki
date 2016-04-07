# Introduction
This page documents events posted by WarpDrive blocks.
Other events provided by ComputerCraft or OpenComputers blocks themselves will not be listed here. Please refer to their respective documentation for that.
Sample are provided for ComputerCraft; OpenComputers adds an address parameter and a different syntax, check their documentation.

# Ship core events

## shipCoreCooldownDone
Sent when Ship core cooldown is finished, use it to trigger the next jump automatically.

```lua
-no parameters-
```

# Enantiomorphic reactor

## reactorActivation
Sent when reactor has been activated.

```lua
-no parameters-
```

## reactorDeactivation
Sent when reactor has been deactivated.

```lua
-no parameters-
```

## reactorPulse
Send periodically when reactor simulation gets updated.
Those are quite frequents, beware!

```lua
lastGenerationRate = os.pullEvent("reactorPulse")
```
* lastGenerationRate is the energy increase since the last pulse.


# Laser weapons
This event applies to both Laser and Laser+Camera.

## laserScanning
Sent when a block has been reached by a laser in scanning mode (i.e. with its beam frequency set to 1420).

```lua
local resultType, x, y, z, blockName, blockMetadata, blockResistance = os.pullEvent("laserScanning")
```
* resultType should be BLOCK. Ignore the event otherwise.
* x, y, z are the absolute block coordinates.
* blockName is the unlocalized name of the block.
* blockMetadata is the metadata for this block.
* blockResistance is the blast resistance of this block so you can adjust your power.

## laserSend
Send when a laser has shoot at target. Use it to start to program the next fire.

```lua
local beamFrequency, beamEnergy = os.pullEvent("laserSend")
```
* beamFrequency is the laser wavelength.
* beamEnergy is the actual energy in that beam including boosters.
