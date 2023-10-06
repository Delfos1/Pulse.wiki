# Creating Forces and Applying them

Forces are extra modifiers to your emitters direction. They can be radial, directional, infinite or exist within a limited range. They can also be local or global. 
You can use and modify the same force for different emitters, as its just referenced inside the emitter. Do consider that any additional force will affect performance.

They are created by doing:

`my_force = new pulse_force(10,-20,180,PULSE_FORCE.POINT,.5)`

`emitter.add_local_force(my_force)`

This will create a force at the relative position of +10 x and -50 y of the emitter, with particles changing their direction towards the center of the force (180 degrees) , but just influencing it by 50% (.5 weight).

If, instead, you decided to use a DIRECTIONAL force, the direction argument would be the angle applied to the particle (as always, 0 deg being the right, 90 up, etc).

`my_force.type = PULSE_FORCE.DIRECTIONAL`

By default, all forces are infinite and local, which means their position is relative to the emitter, and they influence all particles equally, regardless their position.

# Range : Infinite or Limited

If instead you want to restrict the influence of the force, you can apply a range to them. A range can be radial or directional. 

`set_range_radial(radius)`

A radial range is pretty self-explanatory, any particle within the range will be influenced by the force. Any time you apply a range to a force, the weight (or influence) of that force changes linearly from the edge to the center of the force, being 0 at the edge and whichever weight you've set at the center. 

`set_range_directional(north,south,east,west)`

Directional ranges allow you to set a "box" where the force will be active. Setting any of the bounds to -1 will make that bound be infinite, while other numbers will be relative to the center of the force.
Note that the direction of the force and the range are unrelated, and you can have a point type of force within a directional range.

# Local or Global

The difference within local or global comes down to whether the x and y provided is relative to the emission point or if it is a room coordinate.
You set it by:

`my_force.local = true`

# Removing a force from an emitter

To remove a force you simply do

`emitter.remove_local_force(my_force)`