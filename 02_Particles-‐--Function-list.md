# Function list

These are the functions contained within any singular Particle struct. They are used to set different kind of properties. You use them like this:

`particle_local_var.set_size([.2,1],3).set_sprite(s_sprite)`

or

`global.pulse.part_type.particle_name.set_size([.2,1],3).set_sprite(s_sprite)`

or

`emitter.part_type.set_size([.2,1],3).set_sprite(s_sprite)`

## Basic Properties

### set_size
> (_min,_max,_incr=0,_wiggle=0)

Sets the size of the particle in relative terms ( 1 being the full size of the sprite. E.g. a 100px sprite will display at 100px when the size = 1)

All of the arguments admit a size 2 array, which will then modify the x and y values of the size.

Min and Max are launch, Increment and Wiggle are live.

### set_scale
> (scalex,_scaley)

Equivalent to its GM counterpart. It changes the scale of the particles independently of its size.

Live type

### set_life
> (_min,_max)

Equivalent to its GM counterpart. It changes the duration of the particle.

Launch type

### set_color
> (color1,color2=-1,color3=-1,_mode)

It compresses all of GM color functions into one.
If you leave the default mode `__PULSE_COLOR_MODE.COLOR`, it will act as either part_type_color1, part_type_color2 or part_type_color3 depending on the amount of arguments provided.
If the mode is `__PULSE_COLOR_MODE.RGB` or `__PULSE_COLOR_MODE.HSV` , you can provide a size 2 array comprised of the min and max values for each of the channels, like so:

`particle.set_color([125,255],[125,255],[125,255],__PULSE_COLOR_MODE.RGB)` 

or you can provide a single value, like so:

`particle.set_color(125,200,255,__PULSE_COLOR_MODE.RGB)` 

You can't mix the two types, and you can't provide colors.

Live type

### set_alpha
> (alpha1,alpha2=-1,alpha3=-1)

It compresses all of GM alpha functions into one, choosing the right one depending on the arguments provided.

From **0** to **1**

Live type

### set_blend
> (_blend)

**True or False**

Equivalent to its GM counterpart, it changes the particles blend mode to additive.

Live type

### set_speed
> (_min,_max,_incr=0,_wiggle=0)

Equivalent to its GM counterpart

### set_shape
> (_shape)

Equivalent to its GM counterpart. It overwrites set_sprite.

Live type.

### set_sprite
> (_sprite,_animate=false,_stretch=false,_random=true,_subimage=0)

Equivalent to its GM counterpart, but also merging in the new part_type_subimage() function . It overwrites set_shape.

Live type.

### set_orient
> (_min,_max,_incr=0,_wiggle=0,_relative=true)

Equivalent to its GM counterpart.

Min and Max are launch, Increment and Wiggle are live.

### set_gravity
> (_amount,_direction)

It adds a constantly accelerating force in the direction given (for every step, the _amount value is added to the particle's speed).
This value is "live", it updates at any point for all live particles. Interestingly, it can push a particle into negative speed (flipping its direction)

### set_direction
> (_min,_max,_incr=0,_wiggle=0)

Equivalent to its GM counterpart.

Min and Max are launch, Increment and Wiggle are live.

### set_step_particle
> (_number,_step)

Equivalent to its GM counterpart.

### set_death_particle
> (_number,_death)

Equivalent to its GM counterpart.

***
## Transformation Helpers

Transformation helpers are functions that change the basic properties in different ways, and they are intended to help the design of particles or also to create highly dynamic ranges of particles.

### scale_time
> (_factor)
> _factor : factor to which to change the time scale of the particle, relative to the current factor

It changes _Life_, _Speed_ and _Gravity_ so the particle does the same trajectory but at a different time factor (faster or slower), relative to the current time_factor.
Pulse saves an internal variable time_factor that allows the user to restore the particle to its original value. This also mean that if you half the speed and then half it again, the time_factor will be 0.25.
If you wish to make the current values the new "normal" values, just set time_factor=1
If you wish to deal with absolute instead of relative terms, refer to scale_time_abs.


`scale_time(.5)`
[Maybe insert animated example here]
This function will make the particle last half the life time but move twice as fast, effectively performing the same motion in half the time.

### scale_time_abs
> (_factor)
> _factor : factor to which to change the time scale of the particle in absolute terms

It changes _Life_, _Speed_ and _Gravity_ so the particle does the same trajectory but at a different time factor (faster or slower), in absolute terms.
Pulse saves an internal variable time_factor that allows the user to restore the particle to its original value.
If you wish to make the current values the new "normal" values, just set time_factor=1
If you wish to deal with relative instead of absolute terms, refer to scale_time.

`scale_time(.5)
scale_time_abs(1.25)
`
[Maybe insert animated example here]
This function will make the particle last half the life time, and then overwrites that change and makes it last a quarter **more **of the **original **duration.

### scale_space
> (_factor,_shrink_particle)

### scale_space_abs
> (_factor,_shrink_particle)

### set_size_abs
> (_min,_max,_incr=0,_wiggle=0,_mode=0)

Set the size in pixels instead of relative size like the native GM function. It only works with sprites.

### set_final_speed
> (_final_speed,_mode=0,_steps=undefined)

Choose a particle's final speed by changing its acceleration

_final_speed : Final speed desired

_mode : 0 = apply in relation to slowest,shortest lived particle 1 = fastest, long-lived. 2 =  average of both

_steps : achieve the speed in X amount of steps from birth instead.

### reset
It resets ALL basic values to the stored values. You can change every particle's properties by using the built-in GM particle functions, but those values can't be read and won't be stored anywhere.

### prelaunch
> (_struct)
**This is a new functionality under test**
This function is executed for every particle before being created, therefore, you can create any code that transforms the particles in ways that are not contemplated in the basic functions. This is part of a greater plan to have "Dynamic particles".