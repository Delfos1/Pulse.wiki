# What are Particles

Particles are the single, individual element that constitutes a particle effect.
In GM, particles contain all the information required by the effect (life, speed, orientation, direction, etc), not only its visual components (sprite, color, alpha).
Pulse hi-jacks some of these properties to create more advanced effects. Only a few of these properties can be changed per each emitted particle, while other properties change for every particle (even the once already emitted) at once.
I will refer to these as "_launch_" and "_live_" properties.
Any property that has minimum and maximum values is a _launch_ property. Some properties, such as speed, are mixed: The _launch_ state is the starting speed, but the acceleration and the wiggle are _live_.

# Creating Particles in Pulse

Particles in Pulse can be created while creating an emitter, just by writing a name as a string
 
`emitter = new pulse_local_emitter("system","particle")`

Or you can leave it empty to generate a particle named with the default name as in the config file.

You can also create a particle by using
`particle = pulse_make_particle("particle_name")`

All of these option are analogous and create a particle struct in Pulse's global variable `global.pulse`.
To access a particle created with a string only, you can use
`global.pulse.part_types._particle_name_`
or 
`emitter.part_type`

# Function list

## Basic Properties

### set_size
> (_min,_max,_incr=0,_wiggle=0)

Sets the size of the particle in relative terms ( 1 being the full size of the sprite. E.g. a 100px sprite will display at 100px when the size = 1)

### set_scale
> (scalex,_scaley)


### set_life
> (_min,_max)

### set_color
> (color1,color2=-1,color3=-1,_mode)

### set_alpha
> (alpha1,alpha2=-1,alpha3=-1)

### set_blend
> (_blend)

### set_speed
> (_min,_max,_incr=0,_wiggle=0)

### set_shape
> (_shape)

### set_sprite
> (_sprite,_animate=false,_stretch=false,_random=true,_subimage=0)

### set_orient
> (_min,_max,_incr=0,_wiggle=0,_relative=true)

### set_gravity
> (_amount,_direction)
It adds a constantly accelerating force in the direction given (for every step, the _amount value is added to the particle's speed).
This value is "live", it updates at any point for all live particles. Interestingly, it can push a particle into negative speed (flipping its direction)

### set_direction
> (_min,_max,_incr=0,_wiggle=0)

### set_step_particle
> (_number,_step)

### set_death_particle
> (_number,_death)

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

### reset
It resets ALL basic values to the stored values. You can change every particle's properties by using the built-in GM particle functions, but those values can't be read and won't be stored anywhere.

### prelaunch
> (_struct)
**This is a new functionality under test**
This function is executed for every particle before being created, therefore, you can create any code that transforms the particles in ways that are not contemplated in the basic functions. This is part of a greater plan to have "Dynamic particles".