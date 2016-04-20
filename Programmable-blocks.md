All WarpDrive machines comes with an [API](LUA API) to program them using ComputerCraft or OpenComputers.
The API is subject to change, hopefully for the best.

For non-programmers, most machines comes with pre-loaded script for ComputerCraft to use the machines.
Programmers can go through them to understand the API.

When using OpenComputers, remember to mount an floppy or HDD in /disk or you'll loose your configuration at next boot. You may refer to their wiki [here](https://github.com/MightyPirates/OpenComputers/wiki/Tutorial-HardDrives).

The Warp protocol controller comes with a 'startup' program. It'll autostart, preventing access to other programs.

The Warp radar controller comes with a 'ping' and 'scan' programs. The 'ping' is simple console command, while the 'scan' ones provides a GUI supporting CC Advanced monitors.

The Mining laser comes with a 'mine' and 'stop' programs.

The Cloaking device core comes with 'cloak1', 'cloak2', and 'uncloack' programs. As the name implies, cloak1 is for Tier 1, cloak2 is for Tier 2.

The Laser lift is programmable but no program is preloaded:
- energy() gets current energy stats
- mode(strDirection) sets direction control: 'up' to force up, 'down' to force down, 'redstone' to go manual
- active(true/false) sets if lift is completely off or not.

The Monitor, Camera, Laser, LaserCam and ShipScanner are programmable but no program is provided.
For monitor and camera, just use the LUA console and type
```lua
peripheral.wrap("side").freq(YourCCTVfrequencyAsAnInteger)
```

Laser and Laser Camera are bit more complicated, see the dedicated page for [basic](Laser setup (basic)) and [advanced](Laser setup (advanced)) setups.

Scanner doesn't work currently, so forget it for now...