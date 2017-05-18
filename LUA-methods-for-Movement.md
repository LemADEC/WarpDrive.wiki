# Ship controller specific methods

## summon
Summon a specific player
Returns true if the arguments are correct.
```lua
success, namePlayer = shipController.summon(indexPlayer)
```
- indexPlayer is a 0 based index in the array returned by getAttachedPlayers()
- success is true if the arguments are correct. In the opposite, second return value is the error message
- namePlayer is the name of the player that will be considered for summoning
- player summoning will happen after the return from this call
- player will be teleported in front of the ship core as of 1.3.20


## summon_all
Summon all attached players back to the ship.
```lua
shipController.summon_all()
```
- player summoning will happen after the return from this call
- player will be teleported in front of the ship core as of 1.3.20


## jump
Trigger the jump sequence based on previously set properties.
```lua
shipController.jump()
```
- remember to setup your parameters before triggering the jump, after that it's too late


## getAttachedPlayers
Returns the list of attached players.
```lua
stringPlayers, arrayPlayers = shipController.getAttachedPlayers()
```
- stringPlayers is a comma separated list
- arrayPlayers is only available on OpenComputers
- only attached players can be summoned


## getShipSize
Returns the ship mass measured in blocks.
```lua
shipSize = shipController.getShipSize()
```
- this is fairly slow call, make sure you only call it when strictly necessary (i.e. not at every screen refresh)


## getOrientation
Returns the x,y,z vector for the ship front.
```lua
dx, dy, dz = shipController.getOrientation()
```
- dy is always 0, obviously :)
- dx and dz are -1, 0 or +1 depending on ship controller position relative to ship core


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


## getMaxJumpDistance
Type: Integer

Reports the maximum jump distance for current dimension.