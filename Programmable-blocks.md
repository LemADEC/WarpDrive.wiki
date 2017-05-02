# Using Computers  
Most machines include pre-loaded scripts for ComputerCraft and OpenComputers: just place a computer next to the block to start using it. You may also connect them remotely using Wired modems or Cables.  

Right click the computer to open it's console.  

For major machines like Ship controller, Weapon controller and Enantiomorphic reactor core, a 'startup' script will automatically boot and show a user interface.  
For others, scripts are listed on the respective machine's wiki page.  

Remote control is also possible using custom scripts.  

## Usage with ComputerCraft  

To check the pre-loaded scripts type the following command:
```lua
ls
```
If you see only "rom", your computer couldn't see a machine: check that it's actually right next to the machine you want to interface with.  

You can reset the computer by holding Ctrl-R for a few seconds.

You can redirect a program to an attached ComputerCraft monitor like so:
```lua
monitor <connection side> <program to execute>
```
where <connection side> is the monitor position relative to the computer (top, bottom, left, right, back).  

To learn more, check the mod wiki [here](http://www.computercraft.info/wiki/Main_Page) or simply type
```lua
help
```

# Usage with OpenComputers

When using OpenComputers, remember to mount an floppy or HDD in /disk or you'll loose your configuration at next boot. You may refer to their wiki [here](http://ocdoc.cil.li/tutorial:oc3_hard_drives).

To check your connection and the WarpDrive machine mount name, type the following command to see a list of connected devices:
```lua
df
```

You should see a line starting with "warpdrive". At the end of this line, there's the mount name "/mnt/xxx" where xxx is a set of hexadecimal digits. Change to that mount by typing the following:
```lua
cd /mnt/xxx
```

If you can't find a line starting with "warpdrive", your computer couldn't see a machine: check that it's actually right next to the machine you want to interface with.  

You can reset the computer by holding Ctrl-R for a few seconds.

To learn more, check the mod wiki [here](http://ocdoc.cil.li/).


# Programming with WarpDrive
All WarpDrive machines comes with a [[LUA API]] to program them using ComputerCraft or OpenComputers. Use it to unlock the full potential of your setup or build a command center.  

Pre-loaded scripts are a good way to get started. You can read them in-game or directly check them on repository for both [ComputerCraft](https://github.com/LemADEC/WarpDrive/tree/MC1.7/src/main/resources/assets/warpdrive/lua.ComputerCraft) and [OpenComputers](https://github.com/LemADEC/WarpDrive/tree/MC1.7/src/main/resources/assets/warpdrive/lua.OpenComputers).  

To boot with your own startup script, create it before connecting the computer to a WarpDrive machine.  
