# Introduction
Lift is a simple block used to descend from/mount back into your ship.

# Placement
A Lift is usually placed at the bottom of your ship, with a basic energy source. Standing on it will move you down to the first solid block bellow it.  

Like a door, you can place a pressure plate on the block right next to the lift to inverse the direction.  

You can use them similarly inside your ship to move quickly between floors.  

# Crafting
You can produce a Lift block with 1 Magnetizer, 1 Redstone, 1 Wool, 2 Lenses, 1 Computer Interface, 1 Power interface, 2 Glass panes.
Depending on other mods installed, Magnetizer can be replaced with GT Basic Polarizer, IC2 Magnetizer, TE Translocation plate, EIO Redstone alloy,

# Usage
As soon as enough energy is available, entities standing on top or in the beam will be moved down to the base of the beam. You can change the direction with redstone. In which case, entities are transferred on top of the Lift block.  

You can disable/enable its operation using the LUA enable() method.

You can also change the direction using the LUA mode() method.

# Tips and tricks
Anti-gravity is the easiest way to go back to your ship, never underestimate it's lifting power!

The LUA mode takes priority over redstone, allowing to force a constant Up or Down operation.