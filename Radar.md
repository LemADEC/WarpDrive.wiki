![Simple radar setup](https://raw.githubusercontent.com/LemADEC/WarpDrive/MC1.7/wiki/SimpleRadar.png)

A Radar device is a single block structure connected to a ComputerCraft Advanced computer or an OpenComputers.

When requested, the radar will send a ping into deep space, and wait for returning echo of objects detected.
Local planet is also considered during the scan, so, while your ship is orbiting above a planet, you will be able to scan that planet from space.

As of 1.3.x, ship cores and radars can be detected up to 10k radius.
As you increase scan radius, scan duration will take longer, and energy requirement will increase exponentially.

You can hide yourself from other radars using [Warp isolation blocks](Warp isolation block).