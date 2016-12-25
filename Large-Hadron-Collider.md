# Introduction

Particle accelerators were used initially to study the laws of physics, medical application and energy production. Over time, we've become very efficient at building those and use them to produce raw materials for constructs. Nowadays, they're mostly used in 'Defence' systems by the [Wyom Weapons Megacorp](http://worldwarminecraft.net).

A Large Hadron Collider (LHC) setup requires typically several accelerator stages and lots of space to reach it's full potential.
Provided you've enough energy for it, you can transmute scraps resources into various matter and antimatter particles with numerous applications (wip).

# General principles

The first LHC was built on Earth, a long time ago. While the technology have greatly evolved and allowed much smaller designs, the general principle remains the same: progressives acceleration lines or rings injecting into each others.

Due to the extreme energy level reached, different technologies are used for the different acceleration stages:
- The initial 'Normal' accelerator is used for ionization and initial acceleration up to 80% of the speed of light. 
- Intermediary 'Advanced' accelerators can further increased the particles up to 99.9% of light speed. At this point, the particle can no longer accelerate and will actually gain mass as we increase its energy level, up to 400 times.
- Final 'Superior' ring is the actual LHC, increasing particles up to 50 TeV nowadays.

The core of each accelerator is made of 'Electromagnets' placed around the particles trajectory. Particles are transferred between accelerators through 'Injectors' and void pipes made of 'Void shells'. Injectors are oriented and will only take particles from the clockwise or anticlockwise orientation; they'll also inject only in one direction.

Cooling is very important for proper operation of accelerators. Due to the extreme accelerator size and low temperature involved, it'll take a bit of time for your rings to reach operating temperatures. You will need at least one 'Cooler' per accelerator for normal operation.

Even with the uses of superconducting technologies, an accelerator does consume a fair amount of energy. The latest is provided through at least one 'Subspace capacitor', supporting a lot of different energy production units.

The main use for our setup is to create new particles though collision at high energy in a 'Collider'. For this, we need particles coming from 2 opposite opposite directions. This can be from 2 linear accelerator, or a single ring shaped accelerator. In the latest, there's 2 trajectories of particles travelling in clockwise and anti-clockwise orientation.

# Accelerator slice

An accelerator is a sequence of 3x3 vertical slices of blocks:
- the central block is for the 2 beams of particles, it can be air or injector, nothing else.
- the 4 blocks immediately above or below the beams maintain them in the void and orient/accelerate particles. It can be Void shells or Electromagnets. A same slice can neither mix Void shells with Electromagnets, nor mix different tiers. However it can mix plain and glass variants of the same.
- the 4 corner blocks are optional. This is where 'Subspace capacitors', 'Cooler' and 'Collider' are placed. Other blocks will be ignored.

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
This is the only block that can be placed in the particles trajectory.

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