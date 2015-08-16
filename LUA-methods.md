# Generic methods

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
index, message = xxx.deploy(fileName, offsetX, offsetY, offsetZ)
```
- fileName is the schematic to use, as provided during the initial scan
- offsetX/Y/Z is the relative coordinate of the new ship core relative to the scanner block


# Mining laser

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


# Radar

## getResultsCount
Returns the number of results from the scan or -1 if scan is not started or still ongoing.
```lua
count = radar.getResultsCount()
```


## getResult
Returns one of the result from the scan.
```lua
name, x, y, z = radar.result(index)
```
* index starts from 0 for the first result


## pos
Returns the coordinate of the radar in space.
```lua
x, y, z = radar.pos()
```

