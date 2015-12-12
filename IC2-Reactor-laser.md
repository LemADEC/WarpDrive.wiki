You can supercharge your IC2 Reactors using the IC2 Reactor laser, get your power production to the next age, now!

![IC2 Reactor laser in action](https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.7/wiki/IC2reactorLaser.png)

# General principles
The IC2 Reactor Laser monitor is used to cool down an IC2 Reactor through a Laser focus placed into it.
The Laser focus collects the energy inside the chamber while the monitor periodically cool down said focus.

The monitor requires energy to work (no Laser medium, just straight power connection). It needs to be exactly 2 blocks away from a Reactor or its Reactor chamber but not right next to its reactor chamber. Only one focus is cooled at a time but multiple reactors can be cooled by the same monitor.

Each side will light up when a reactor is detected so you can quickly check your setup.

# Programming
You can monitor the energy level of your IC2 Reactor laser using the method 'energy' as explained in the LUA API.