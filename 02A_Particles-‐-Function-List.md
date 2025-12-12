The particle class is the parent constructor of all particles in Pulse. Currently the particles that can be done in pulse are GameMaker particles and Instance Particles.

# Member Variables

A `particle` will contain the following variables:

| Variable      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
|    name      | String   | Name of the particle used by Pulse to identify, fetch, clone, delete, etc. |
|    type      | Real     | The type of Pulse Particle. Can be either GM Particle or Instance Particle. |
|    index     |  GM Particle or Object ID  | Stores the index of the GM Particle or Object ID |
|    size      |  Array  | An array containing the size of the particle for both axis. Structured as `[min x, min y, max x, max y, acc x, acc y, wiggle x wiggle y]` |
|      scale    |  Array  | An array containing the scale of the particle for both axis. Structured as `[x,y]` |
|      life     |  Array  | An array containing the life range of the particle. Structured as `[min,max]` |
|       color   |  Array  | An array containing the colors of the particle. Structured as `[colorA,colorB,colorC]`. If in RGB or HSV mode, it will be structured as `[[Red/Hue min,max],[Green/Sat min,max],[Blue/Value min,max]]` |
|     color_mode     |  Real (enum)  | It indicates the color mode the particles is currently using. Can be `COLOR = 1,	RGB	= 2,	MIX = 3, HSV = 4 ` |
|     alpha     |   Array   | An array containing the alpha range of the particle. Structured as `[Start,MidPoint,End]`. Array can be smaller depending on the particle |
|     blend     |  Bool  | Whether the particle will blend additively or not. |
|     speed     |   Array     | An array containing the speed range of the particle. Structured as `[min,max,acc,wiggle]` |
|     shape     |  Constant  | A constant member of `pt_shape` |
|     sprite     |   Array     | An array containing the sprite properties of the particle. Structured as `[sprite Asset, Animate , Stretch , Random , SubImage]` |
|     set_to_sprite     | Bool   | Whether the particle has a sprite or has a shape |
|     orient     |   Array     | An array containing the orientation range of the particle. Structured as `[min,max,acc,wiggle,orient to path]` |
|     gravity     |   Array     | An array containing the gravity affecting the particle. Structured as `[force,angle]` |
|     direction     |   Array     | An array containing the direction range of the particle. Structured as `[min,max,acc,wiggle]` |
|     death_type     |  Pulse Particle  | The particle to be emitted at the current particle's death. |
|     death_number     |  Real  | Amount of particles to be emitted at death. |
|     step_type     |  Pulse Particle  | The particle to be emitted at each step of the current particle. |
|     step_number     |  Real  | Amount of particles to be emitted per step. |
|     subparticle    | Pulse Sub Particle   | A particle that mirrors the parent particle in every way except in its Death Particle. |
|     on_collision     |  Bool  | Whether the particle changes to the subparticle when a collision is detected. |
|     time_factor     |  Real  | The current time factor of the particle, useful for making slow-motion particles. |
|     space_factor     |  Real  | The current space factor of the particle, useful for changing the size of an effect overall. |

# Constructors

### pulse_particle **constructor**
```gml
new pulse_particle([_name])
``` 
| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _name | String | Name of the particle. Will use default particle name if left empty     | 

It creates a new GameMaker particle. This particle should be stored for the proper functioning of the library.

### pulse_instance_particle **constructor**
```gml
new pulse_instance_particle(object,[_name])
``` 
| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| object| Object | Object that will be created and passed data as a particle     | 
| _name | String | Name of the particle. Will use default particle name if left empty     | 

It creates a new Instance particle. This particle should be stored for the proper functioning of the library.

It has two additional variables:

| Variable     | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| alpha_mode  | Bool | Whether or not the particle uses an animation curve to interpolate its alpha or uses lerp.     | 
| alpha_curve | Animation Curve | The animation curve to use.     | 


# Function List

## Basic Properties

### .set_size
`.set_size(_min,_max,[_incr],[_wiggle])`

| Argument      | Datatype      | Purpose       | Type       |
| ------------- | ------------- |---------------|:-------------:|
| _min      | Real or Array | Size range minimum. Supply a size 2 array to divide the size into [x,y]                                  | Launch |
| _max      | Real or Array |  Size range maximum. Supply a size 2 array to divide the size into [x,y]                                 | Launch |
| [_incr]   | Real or Array | Size increment/decrease per step. Supply a size 2 array to divide the increment into [x,y] *DEFAULT = 0* | Live   |
| [_wiggle] | Real or Array | Size wiggle per step. Supply a size 2 array to divide the wiggle into [x,y] *DEFAULT = 0*                | Live   |

Sets the size of the particle in relative terms ( `1` being the full size of the sprite. E.g. a 100px sprite will display at 100px when `size = 1`)

All of the arguments admit a size 2 array, which will then modify the x and y values of the size separately.

***

### .set_scale
`.set_scale([_scalex],[_scaley])`

| Argument      | Datatype      | Purpose       | Type       |
| ------------- | ------------- |---------------|:-------------:|
| _scalex   | Real | Scale on the x axis                                 | Live |
| _scaley   | Real | Scale on the y axis                                 | Live |

Equivalent to its GM counterpart. It changes the scale of the particles independently of their size.
Leaving either of the arguments undefined will keep the property unchanged.

***

### .set_life
`.set_life(_min,_max)`

| Argument      | Datatype      | Purpose       | Type       |
| ------------- | ------------- |---------------|:-------------:|
| _min   | Real | Life range minimum. In steps.        | Launch |
| _max   | Real | Life range maximum. In steps.        | Launch |

Equivalent to its GM counterpart. It changes the duration of the particle.

***

### set_color
`.set_color(_color1,[_color2],[_color3],[_mode])`

| Argument      | Datatype      | Purpose       | Type       |
| ------------- | ------------- |---------------|:-------------:|
| _color1     | Constant.Color, Real or Array | Color at birth.   Can be a color, a Red value, a Hue value, or an array [minimum,maximum] of Red/Hue                                | Live |
| [_color2]   | Real or Array |  Color at midpoint or death.  Can be a color, a Green value, a Saturation value, or an array [minimum,maximum] of Green/Saturation                                 | Live |
| [_color3]   | Real or Array |  Color at death. Can be a color, a Blue value, a Value value, or an array [minimum,maximum] of Blue/Value | Live |
| [_mode]     | Enum | Color Mode to be used for the particles. Can be `__PULSE_COLOR_MODE.COLOR` , `__PULSE_COLOR_MODE.RGB` , `__PULSE_COLOR_MODE.HSV` , `__PULSE_COLOR_MODE.MIX`| Live   |

It compresses all of GM color functions into one.
If you leave the default mode `__PULSE_COLOR_MODE.COLOR`, it will act as either part_type_color1, part_type_color2 or part_type_color3 depending on the amount of arguments provided.
If the mode is `__PULSE_COLOR_MODE.RGB` or `__PULSE_COLOR_MODE.HSV` , you can provide a size 2 array comprised of the min and max values for each of the channels, like so:

`particle.set_color([125,255],[125,255],[125,255],__PULSE_COLOR_MODE.RGB)` 

or you can provide a single value, like so:

`particle.set_color(125,200,255,__PULSE_COLOR_MODE.RGB)` 

You can't mix the two types, and you can't provide colors.
| Mode | Input types |
| ---- | :-------:|
| __PULSE_COLOR_MODE.COLOR | will use **one to three colors**, and interpolate them throughout the particles life. |
 |__PULSE_COLOR_MODE.RGB | will use either **three values or three arrays**, corresponding to the minimum and maximum values of the Red,Green and Blue components |
|__PULSE_COLOR_MODE.HSV  | will use either **three values or three arrays**, corresponding to the minimum and maximum values of the Hue,Saturation and Value components |
|__PULSE_COLOR_MODE.MIX |will use two **colors**, which will be mixed at random for each particle.|

***

### set_alpha
`.set_life(alpha1,[allpha2],[alpha3])`

| Argument      | Datatype      | Purpose       | Type       |
| ------------- | ------------- |---------------|:-------------:|
| alpha1   | Real | Alpha at birth. Must be a number from 0 to 1           | Live   |
| [alpha2 ]  | Real |  Alpha at midpoint (or death). Must be a number from 0 to 1          | Live   |
| [alpha3 ]  | Real |  Alpha at death. Must be a number from 0 to 1        | Live   |

It compresses all of GM alpha functions into one.
If provided a single argument, it will apply a single alpha for the particle ( part_type_alpha1() )
If provided with two arguments, it will apply a starting alpha and an alpha for the death of the particle ( part_type_alpha2() )
If provided with three arguments, it will apply a starting alpha , a mid point alpha and an alpha for the death of the particle ( part_type_alpha3() )

***

### .set_blend
`.set_blend(_blend)`

| Argument      | Datatype      | Purpose       | Type       |
| ------------- | ------------- |---------------|:-------------:|
| _blend | Bool | Whether to set the blendmode of the particle to additive (true) or not (false)         | Live   |

Equivalent to its GM counterpart, it changes the particles blend mode to additive.

***

### set_speed
`.set_speed(_min,_max,[_incr],[_wiggle])`
| Argument      | Datatype      | Purpose       | Type       |
| ------------- | ------------- |---------------|:-------------:|
| _min      | Real | The minimum starting speed of a particle, in pixels per game frame.                               | Launch |
| _max      | Real | The maximum starting speed of a particle, in pixels per game frame.                                 | Launch |
| [_incr]   | Real | The acceleration of a particle. It can be a negative number, in pixels per game frame. *DEFAULT = 0*     | Live   |
| [_wiggle] | Real | Speed wiggle per step *DEFAULT = 0*                  | Live   |

Equivalent to its GM counterpart, sets the range of possible starting speed for a particle.

***

### set_shape
`.set_shape(_shape)`
| Argument      | Datatype      | Purpose       | Type       |
| ------------- | ------------- |---------------|:-------------:|
| _shape | Constant.ParticleShape | The shape for the particle. Must be a constant of the kind `pt_shape_(...)`                            | Live |

Equivalent to its GM counterpart, it changes the appearance of the particle to one of the constants provided in GameMaker. It overwrites `set_sprite`.

***

### set_sprite
`.set_sprite(_sprite,[_animate]=false,[_stretch]=false,[_random]=true,[_subimage]=0)`
| Argument      | Datatype      | Purpose       | Type       |
| ------------- | ------------- |---------------|:-------------:|
| _sprite| Asset.Sprite | The sprite assigned to the particle                   | Live |
| [_animate]| Bool | Whether the sprite animates or not                   | Live |
| [_stretch]| Bool | Whether the animation stretches to the duration of the particle or loops back when it finishes          | Live |
| [_random]| Bool | Whether the starting frame is random or not          | Launch |
| [_subimage]| Real | Picks the starting frame for the particle.          | Launch  |

Equivalent to its GM counterpart, but also merging in `part_type_subimage()` . It overwrites `set_shape`.

***

### set_orient
`.set_orient(_min,_max,[_incr],[_wiggle])`
| Argument      | Datatype      | Purpose       | Type       |
| ------------- | ------------- |---------------|:-------------:|
| _min      | Real | Orientation range minimum. Expressed in degrees.                                 | Launch |
| _max      | Real | Orientation range maximum. Expressed in degrees.                                 | Launch |
| [_incr]   | Real | Orientation increment/decrease per step. Expressed in degrees.  *DEFAULT = 0*     | Live   |
| [_wiggle] | Real | Orientation wiggle per step. Expressed in degrees.  *DEFAULT = 0*                  | Live   |
| [_relative] | Bool | Whether the orientation changes with the trajectory of the particle or not.     *DEFAULT = TRUE*             | Live   |

Equivalent to its GM counterpart `part_type_orientation`.

***

### set_gravity
`.set_gravity(_amount,_direction)`
| Argument      | Datatype      | Purpose       | Type       |
| ------------- | ------------- |---------------|:-------------:|
| _amount       | Real | Amount of force applied to the particle every step, in pixels.      | Live |
| _direction    | Real | Direction of the force. Expressed in degrees.                       | Live |

It adds a constantly accelerating force in the direction given (for every step, the `_amount` value is added to the particle's speed).
Interestingly, it can push a particle into negative speed , flipping its direction, something that can't be done with the speed from the particle.

***

### set_direction
`.set_direction(_min,_max,[_incr],[_wiggle])`
| Argument      | Datatype      | Purpose       | Type       |
| ------------- | ------------- |---------------|:-------------:|
| _min      | Real | The minimum direction angle of a particle, in degrees.               | Launch |
| _max      | Real | The maximum starting direction angle of a particle, in degrees.      | Launch |
| [_incr]   | Real | Direction increment/decrease per step, in degrees. *DEFAULT = 0*     | Live   |
| [_wiggle] | Real | Direction wiggle per step, in degrees.  *DEFAULT = 0*                | Live   |

Equivalent to its GM counterpart, it sets a range of directions for a particle. In Pulse, this will often be handled by the emitter so this is not necessary.


***

### set_step_particle
`.set_step_particle(_number,_step)`
| Argument      | Datatype      | Purpose       | Type       |
| ------------- | ------------- |---------------|:-------------:|
| _number      | Real | The amount of particles to be emitted.             | Live |
| _step      | Particle index or Pulse Particle | The particle to be emitted.      | Live |

Equivalent to its GM counterpart, the particle will emit a set amount of particles every step. The particle provided can be an index of a GameMaker Particle Type or a Pulse Particle. It can't be an instance particle or a particle of a different kind.

***

### set_death_particle
`.set_death_particle(_number,_death)`
| Argument      | Datatype      | Purpose       | Type       |
| ------------- | ------------- |---------------|:-------------:|
| _number      | Real | The amount of particles to be emitted.             | Live |
| _death   | Particle index or Pulse Particle | The particle to be emitted.      | Live |

Equivalent to its GM counterpart. It emits the selected particles at the end of the particle's life. The particle provided can be an index of a GameMaker Particle Type or a Pulse Particle. It can't be an instance particle or a particle of a different kind.

***

### set_death_on_collision
`.set_death_on_collision(_number,_death)`
| Argument      | Datatype      | Purpose       | Type       |
| ------------- | ------------- |---------------|:-------------:|
| _number      | Real | The amount of particles to be emitted.             | Live |
| _death   | Particle index or Pulse Particle | The particle to be emitted.      | Live |

Sets a particle to be emitted at death when Pulse detects a collision with the emitter. The precision and location of the emitted particle might not be where you expect it to, so experimentation is advised. This creates a subparticle that mirrors the parent particle, but with the specified death particle. The particle provided can be an index of a GameMaker Particle Type or a Pulse Particle. It can't be an instance particle or a particle of a different kind.

***
## Transformation Helpers

Transformation helpers are functions that change the basic properties in different ways, and they are intended to help the design of particles or also to create highly dynamic ranges of particles.

### scale_time
`.scale_time(_factor)`
| Argument      | Datatype      | Purpose       | Type       |
| ------------- | ------------- |---------------|:-------------:|
| _factor| Real | Factor to which to change the time scale of the particle, relative to the current factor.         | Launch & Live |

It changes _Life_, _Speed_, _Orientation_ and _Gravity_ in such way that the particle makes the same trajectory but at a different time factor (faster or slower), relative to the current time_factor.
Pulse saves an internal variable `time_factor` that allows the user to restore the particle to its original value. This also mean that if you half the speed and then half it again, the time_factor will be 0.25.
If you wish to make the current values the new "normal" values, just set `time_factor=1`
If you wish to deal with absolute instead of relative terms, refer to `scale_time_abs`.

***

### scale_time_abs
`.scale_time_abs(_factor)`
| Argument      | Datatype      | Purpose       | Type       |
| ------------- | ------------- |---------------|:-------------:|
| _factor| Real | Factor to which to change the time scale of the particle, in absolute terms.         | Launch & Live |

It changes _Life_, _Speed_, _Orientation_ and _Gravity_ in such way that the particle makes the same trajectory but at a different time factor (faster or slower),  in absolute terms.
If you wish to make the current values the new "normal" values, just set `time_factor=1`
If you wish to deal with relative instead of absolute terms, refer to `scale_time`.

***

### scale_space
`.scale_space(_factor,_shrink_particle)`
| Argument      | Datatype      | Purpose       | Type       |
| ------------- | ------------- |---------------|:-------------:|
| _factor| Real | Factor to which to change the space scale of the particle, in relative terms.         | Launch & Live |
| _shrink_particle| Bool | Whether to shrink the scale of the particle proportionally or not         | Launch |

It changes _Speed_ and _Gravity_ in such way that the particle makes the same trajectory but at a different scale (smaller or bigger), in relative terms.
If you wish to make the current values the new "normal" values, just set `space_factor=1`
If you wish to deal with absolute instead of relative terms, refer to `scale_space_abs`.

***

### scale_space_abs
`.scale_space_abs(_factor,_shrink_particle)`
| Argument      | Datatype      | Purpose       | Type       |
| ------------- | ------------- |---------------|:-------------:|
| _factor| Real | Factor to which to change the space scale of the particle, in absolute terms.         | Launch & Live |
| _shrink_particle| Bool | Whether to shrink the scale of the particle proportionally or not         | Launch |

It changes _Speed_ and _Gravity_ in such way that the particle makes the same trajectory but at a different scale (smaller or bigger),  in absolute terms.
If you wish to make the current values the new "normal" values, just set `space_factor=1`
If you wish to deal with absolute instead of relative terms, refer to `scale_space_abs`.

***

### set_size_abs
`.set_size_abs(_min,_max,[_incr]=0,[_wiggle]=0,[_mode]=0)`
| Argument      | Datatype      | Purpose       | Type       |
| ------------- | ------------- |---------------|:-------------:|
| _min      | Real or Array | Size range minimum, in pixels. Supply a size 2 array to divide the size into [x,y]                                  | Launch |
| _max      | Real or Array |  Size range maximum, in pixels. Supply a size 2 array to divide the size into [x,y]                                 | Launch |
| [_incr]   | Real or Array | Size increment/decrease per step, in pixels. Supply a size 2 array to divide the increment into [x,y] *DEFAULT = 0* | Live   |
| [_wiggle] | Real or Array | Size wiggle per step, in pixels. Supply a size 2 array to divide the wiggle into [x,y] *DEFAULT = 0*                | Live   |
| _mode| Real | Defines which side to take as reference. 0 = average of width and height of sprite, 1 = use as reference the largest side, 2 = use the smallest side         | N/A |

Set the size in pixels instead of relative size like the native GM function. It takes as a reference a side of the sprite assigned or a fixed size of 64px for GM's shapes. It can use either the shortest side, the longest side, or an average of both.

***

### set_final_speed
`.set_final_speed(_final_speed,_mode=0,_steps=undefined)`
| Argument      | Datatype      | Purpose       | Type       |
| ------------- | ------------- |---------------|:-------------:|
| _final_speed | Real | Final speed desired, in pixels per step.         | Live |
| [_mode] | Real | 0 = apply in relation to slowest,shortest lived particle 1 = fastest, long-lived. 2 =  average of both . **DEFAULT: 0**        | N/A |
| [_steps] | Real | Achieve the desired speed in X amount of steps from birth, instead of considering total life.   . **DEFAULT: undefined (_mode applies)**       | N/A |

Change a particle's acceleration by choosing the speed of the particle at the end of its life. This can be applied to either the slowest, shortest lived particles, to the fastest and longest lived or to an average of both. If the particle doesn't have a range of life or speed (the minimum and the maximum for both properties are the same) this is irrelevant.
If a fixed amount of steps is defined this also overrides the life range.

***

### set_final_size
`.set_final_size(_final_size,_mode=0,_steps=undefined)`
| Argument      | Datatype      | Purpose       | Type       |
| ------------- | ------------- |---------------|:-------------:|
| _final_size | Array or Real | Final size desired, in percentage. can be an array [width,height] or a Real         | Live |
| [_mode] | Real | 0 = apply in relation to smallest,shortest lived particle 1 = biggest, long-lived. 2 =  average of both. **DEFAULT: 0**        | N/A |
| [_steps] | Real | Achieve the desired size in X amount of steps from birth, instead of considering total life.   . **DEFAULT: undefined (_mode applies)**       | N/A |

Change a particle's size change per step by choosing the relative size of the particle at the end of its life. This can be applied to either the smallest, shortest lived particles, to the biggest and longest lived or to an average of both. If the particle doesn't have a range of life or size(the minimum and the maximum for both properties are the same) this is irrelevant.
If a fixed amount of steps is defined this also overrides the life range.
An array can be supplied to have different final sizes in width and height.

***

### set_revolutions_over_life
`.set_revolutions_over_life(_revolutions,_cw,_mode=0,_steps=undefined)`
| Argument      | Datatype      | Purpose       | Type       |
| ------------- | ------------- |---------------|:-------------:|
| _revolutions | Real | Total amount of revolutions (spins on its own axis)         | Live |
| _cw|  Real | Clockwise movement (true) or Counter-clockwise (false)        | Live |
| [_mode] | Real | 0 = apply in relation to shortest lived particle 1 = longest-lived. 2 =  average of both. **DEFAULT: 0**        | N/A |
| [_steps] | Real | Revolutions over X amount of steps from birth instead of taking the whole life of the particle into account.   . **DEFAULT: undefined (_mode applies)**       | N/A |

Choose a particle's total amount of spins by changing its rate of change, measured in degrees. This changes the orientation of the particle.

***

### set_arc_trajectory
`.set_arc_trajectory(_final_size,_mode=0,_steps=undefined)`
| Argument      | Datatype      | Purpose       | Type       |
| ------------- | ------------- |---------------|:-------------:|
| _arc | Real | The arc described by the particle's trajectory before accounting for acceleration or gravity. 0 =  linear, 1 = full circle         | Live |
| [_mode] | Real | 0 = apply in relation to slowest,shortest lived particle 1 = fastest, long-lived. 2 =  average of both. **DEFAULT: 0**        | N/A |
| [_steps] | Real | Achieve the desired arc in X amount of steps from birth, instead of considering total life.   . **DEFAULT: undefined (_mode applies)**       | N/A |

Changes a particle's trajectory (direction) by changing its rate of change in degrees per step. An arc of 0 means no change, an arc of 1 means a complete circle. The arc can be negative to turn to the other side, or be more than 1 to make the particle perform smaller "orbits". This can be applied to either the smallest, shortest lived particles, to the biggest and longest lived or to an average of both. If the particle doesn't have a range of life or size(the minimum and the maximum for both properties are the same) this is irrelevant.
If a fixed amount of steps is defined this also overrides the life range.

***

### reset
It resets ALL basic values to the stored values and updates the subparticle if there is one.
