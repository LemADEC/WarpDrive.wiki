# Introduction

Particle accelerators were used initially to study the laws of physics, medical application and energy production. Over time, we've become very efficient at building those and use them to produce raw materials for constructs. Nowadays, they're mostly used in 'Defence' systems by the [Wyom Weapons Megacorp](http://worldwarminecraft.net).

A Large Hadron Collider (LHC) setup requires typically several accelerator stages and lots of space to reach it's full potential.
Provided you've enough energy for it, you can transmute scraps resources into various matter and antimatter particles with numerous applications (wip).

# General principles

The first LHC was built on Earth, a long time ago. While the technology have greatly evolved and allowed much smaller designs, the general principle remains the same: progressives acceleration lines or rings injecting into each others.

Due to the extreme energy level reached, different technologies are used for the different acceleration stages:
- The initial 'Normal' accelerator is used for ionization and initial acceleration up to 80% of the speed of light. 
- Intermediary 'Advanced' accelerators can further increased the particles up to 99.9% of light speed. At this point, the particle can no longer accelerate and will actually gain mass as we increase its energy level, up to 400 times.
- Final 'Superior' ring is the actual LHC, increasing particles energy up to 50 TeV nowadays.

An 'Injector' is used to insert particles at initial low speed. To avoid friction on their trajectory, particles are encased in 'Void shells', allowing them to reach extreme speeds. Their trajectory, acceleration and focusing are controlled through the main 'Electromagnets' (*) placed right around the 'Void shells'. Adding 'Electromagnets' of higher or lower tiers will change particles trajectories and transfer them between accelerators through 'Accelerator output' and 'Accelerator input' nodes. Once the target speed is reached, particles are deviated into a collision course in a 'Collider' node.

Cooling is very important for proper operation of accelerators. Due to the extreme accelerator size and low temperature involved, it'll take a bit of time for your rings to reach operating temperatures. You will need at least one 'Cooler' per accelerator for normal operation.

Even with the uses of superconducting technologies, an accelerator does consume a fair amount of energy. The latest is provided through at least one 'Subspace capacitor', supporting a lot of different energy production units.

The main use for our setup is to create new particles though collision at high energy in a 'Collider'. For this, we need particles coming from 2 opposite opposite directions. This can be from 2 linear accelerators, or a single ring shaped accelerator. In the latest, there's 2 trajectories of particles travelling in clockwise and anti-clockwise orientation.

# Void shell

Void shells are the pipes of your accelerated particles. xxxx

# Accelerator slice xxx

An accelerator is a sequence of 3x3 vertical slices of blocks:
- the central block is for the 2 beams of particles, it shall be only made of 'Void shell', nothing else.
- the 4 blocks immediately above or below the beams are the main 'Electromagnets'. They are used to maintain the particles in the void (focusing), accelerate them and orient them. It can be Void shells or Electromagnets, anything else will be ignored.
- the 4 corner blocks are optional. This is where 'Subspace capacitors', 'Cooler' and 'Collider' are placed. Other blocks will be ignored.
A same slice can neither mix Void shells with Electromagnets, nor mix different tiers. However it can mix plain and glass variants of the same.

. | model | .
---- | ---- | ---- | ---- 
Corner | Shell | Corner
Shell | Beams | Shell
Corner | Shell | Corner


# Accelerator controller

The controller is the heart of your setup, directly connected to one of the electromagnets.
There can be only one for all your connected accelerators. Adding another one will jam the system until one remains.

As the name implies, the controller is where you can start and adjust the accelerators.

# Injector

xxx

# Accelerator input/output

An accelerator output is oriented and will only take particles from the clockwise or anticlockwise orientation; similarly, an accelerator input only inserts in one direction.

# Collider

xxx

# Void shells

xxx

# Electromagnets

xxx

# Cooler

xxx

# Subspace capacitor

xxx





# Usage

_When placing a single sided force field projector, keep the projected area behind you._
_The projecting side is visible on the block texture, representing the current shape modification._

_Right click a projector with a shape in hand to apply it. Existing shape will be returned. You'll need 2 shape modification to change a double sided projector._

_Right click a projector with an upgrade in hand to apply it._
_Shift-right click a projector to dismount an upgrade. You might need an empty hand for that._

_Projectors keep their shape, upgrade and Beam frequency when broken._