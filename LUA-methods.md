# Generic methods


## interfaced()
Returns a mod specific message.
```lua
message = xxx.interfaced()
```
- message is a mod specific string, mostly for mod debug purpose


## position()
Returns a mod specific message.
```lua
x, y, z = xxx.position()
```
- x, y, z are the block coordinates in the current dimension


## version()
Returns a mod specific message.
```lua
major, minor, build = xxx.version()
```
- major, minor, build are the version numbers for the mod. For example 1.3.31 will return respectively 1, 3 and 31.


## energy()
Returns the current energy state of this block. All values are returned in EU.
```lua
current, capacity, outputRate = xxx.energy()
```
- current is the current energy quantity stored
- capacity is the maximum storage capacity
- outputRate is the average energy output per tick or nil (depending on the block)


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
statusString, isActive, energyLevel, currentLayer, mined, mineCount = miner.state()
```
- statusString is a humanly readable status of the mining laser
- isActive is true when scanning or mining is ongoing
- mined and mineCount gives the progression on currentLayer Y level

For a laser tree farm:
```lua
statusString, isActive, energyLevel, totalHarvested, harvested, harvestCount
```
- statusString is a humanly readable status of the machine
- isActive is true when scanning or mining is ongoing
- totalHarvested is the number of items collected
- harvested and harvestCount gives the progression of current harvest (in blocks)


# Scanner specific methods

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
index, message = xxx.deploy(fileName, offsetX, offsetY, offsetZ, rotation)
```
- fileName is the schematic to use, as provided during the initial scan
- offsetX/Y/Z is the relative coordinate of the new ship core relative to the scanner block
- rotation is the number 90 deg steps of rotation


# Mining laser specific methods

-none-


# Laser tree farm specific methods

-none-


# Radar specific methods


## getResults
Returns all the scan results or nil if scan is not started or still ongoing.
```lua
results = { radar.getResults() }
countResults = #results
type, name, x, y, z, mass = results[1]
```
- results is an array, each line is similar to getResult().

Note: due to CC limitation, you might need to use getResult() instead of this method.


## getResultsCount
Returns the number of results from the scan or -1 if scan is not started or still ongoing.
```lua
count = radar.getResultsCount()
```


## getResult
Returns one of the result from the scan.
```lua
success, type, name, x, y, z, mass = radar.result(index)
```
- index starts from 0 for the first result


# Enantiomorphic reactor specific methods

## instability
Returns the 4 instability values (100 is the point when the reactor explodes)
```lua
inst0, inst1, inst2, inst3 = reactor.instability()
```

## release
Sets the reactor to output all energy or disables outputting of energy.
```lua
isReleasing = reactor.release()

isReleasing = reactor.release(isManualMode)
```
* setting to false will disable all release modes.
* setting to true will release all energy with no abore nor rate criteria.

This is used to overload your ship systems with energy, it'll usually starve your reactor pretty quickly. Good, for those emergency situations...

The reactor mode can be changed at any time during its operation.


## releaseRate
Releases at most that much energy per tick
```lua
releaseModeString, releaseRate = reactor.releaseRate()

releaseModeString, releaseRate = reactor.releaseRate(newRate)
```
* releaseModeString can be "OFF", "MANUAL", "ABOVE" or "RATE"
* setting a zero or negative rate will disable all release modes.
* setting a positive rate will enable release in "RATE" mode.

This will limit how much energy can be drown from the reactor. It's very useful when you need power right away but it may also starve your reactor.

The reactor mode can be changed at any time during its operation.


## releaseAbove
Releases any energy stored internally once a given threshold is reached.
```lua
releaseModeString, releaseAbove = reactor.releaseAbove()

releaseModeString, releaseAbove = reactor.releaseAbove(newThreshold)
```
* releaseModeString can be "OFF", "MANUAL", "ABOVE" or "RATE"
* setting a zero or negative rate will disable all release modes.
* setting a positive rate will enable release in "ABOVE" mode.

This behaves independently of current energy increase, so you may consume more power than you're actually generating, hence giving a temporary boost to your production when needed (read: weapon and shield systems).
With this setting, you require more power to boot up the reactor, but it'll warm up faster.

The reactor mode can be changed at any time during its operation.


# Enantiomorphic reactor stabilisation laser specific methods
## hasReactor
Returns true if the laser can see a reactor and false otherwise
```lua
hasReactor = laser.hasReactor()
```


## side
Returns 0-3 depending on which side of the reactor its on
```lua
laserSide = laser.side()
```


## sendLaser
Sends a laser of that much energy to stabilize the reactor
```lua
laser.sendLaser(amount)
```

# Ship controller specific methods

## summon
Summon a specific player
Returns true if the arguments are correct.
```lua
shipController.summon(playerIndex)
```
* playerIndex is a 1 based index in the array returned by getAttachedPlayers()
* player summoning will happen after the return from this call
* player will be teleported in front of the ship core as of 1.3.20


## summon_all
Summon all attached players back to the ship.
```lua
shipController.summon_all()
```
* player summoning will happen after the return from this call
* player will be teleported in front of the ship core as of 1.3.20


## jump
Trigger the jump sequence based on previously set properties.
```lua
shipController.jump()
```
* remember to setup your parameters before triggering the jump, after that it's too late


## getAttachedPlayers
Returns the list of attached players.
```lua
stringPlayers, arrayPlayers = shipController.getAttachedPlayers()
```
* stringPlayers is a comma separated list
* arrayPlayers is only available on OpenComputers
* only attached players can be summoned


## getShipSize
Returns the ship mass measured in blocks.
```lua
shipSize = shipController.getShipSize()
```
* this is fairly slow call, make sure you only call it when strictly necessary (i.e. not at every screen refresh)


## getOrientation
Returns the x,y,z vector for the ship front.
```lua
dx, dy, dz = shipController.getOrientation()
```
* dy is always 0, obviously :)
* dx and dz are -1, 0 or +1 depending on ship controller position relative to ship core


## getEnergyRequired
Returns energy required for jumping with current mode and mass, on given distance
```lua
energyRequired = shipController.getEnergyRequired(distance)
```


## isInSpace, isInHyperspace
Type: Boolean

Returns the status for the current ship position.


## isAttached
Type: Boolean

Reports if a ship core was found. Use it to confirm the ship is ready during boot time/chunk loading.
