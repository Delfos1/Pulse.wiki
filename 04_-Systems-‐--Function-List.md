# Function list

These are the functions contained within any singular System struct. They are used to set different kind of properties. You use them like this:

```gml

// from a variable referencing a stored system or a local system

system.set_update(false).set_draw(false)

// or from the emitter itself

emitter.part_system.set_update(false).set_draw(false)
 ```


# Property Setters


### set_depth
`.set_depth([_depth])`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:-------------:|
| _depth        | Real   | Depth of the System |

 Sets the draw depth of the system.
Equivalent to GM's [part_system_depth](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Drawing/Particles/Particle_Systems/part_system_depth.htm) .

***

### set_update
`.set_update(_auto)`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:-------------:|
| _auto| Bool | Whether the system updates with every step automatically (true) or not (false) |

Sets whether the system is updating automatically every step or not. By default this is true.
Equivalent to GM's [part_system_automatic_update](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Drawing/Particles/Particle_Systems/part_system_automatic_update.htm)

***

### set_draw
`.set_draw(_auto)`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:-------------:|
| _auto| Bool | Whether the system draws with every step automatically (true) or not (false) |

Sets whether the system is drawing automatically every step or not. By default this is true.
Equivalent to GM's [part_system_automatic_draw](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Drawing/Particles/Particle_Systems/part_system_automatic_draw.htm)

***

### set_layer
`.set_layer(_layer)`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:-------------:|
| _layer| Room Layer | The layer where the system will be rendered |

Sets the system to a room layer. Equivalent to GM's [part_system_layer](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Drawing/Particles/Particle_Systems/part_system_layer.htm)

***

### set_draw_oldtonew
`.set_draw_oldtonew(_bool)`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:-------------:|
| _bool| Bool | Whether the old particles are drawn first (true) or last (false) |

Sets the draw order of the particles. Equivalent to GM's [part_system_draw_order](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Drawing/Particles/Particle_Systems/part_system_draw_order.htm)

***

### set_color
`.set_color(_color,_alpha)`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:-------------:|
| _color| Constant.Color | Color for the system. c_white displays the system normally |
| _alpha| Real | Alpha for the system, from 0 (transparent) to 1 (opaque) |

Sets the color and alpha of the whole system. Equivalent to GM's [part_system_colour](https://manual.gamemaker.io/monthly/en/#t=GameMaker_Language%2FGML_Reference%2FDrawing%2FParticles%2FParticle_Systems%2Fpart_system_colour.htm)

***

### set_position
`.set_position(_x,_y)`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:-------------:|
| _x| Real | X coordinate |
| _y| Real | Y coordinate |

Sets the position of the system. Systems are always at [0,0] by default. Equivalent to GM's [part_system_position](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Drawing/Particles/Particle_Systems/part_system_position.htm)

***

### set_angle
`.set_angle(_angle )`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:-------------:|
| _angle | Real | New angle of the system, in degrees|

Sets the angle of the system. Equivalent to GM's [part_system_angle](
https://manual.gamemaker.io/monthly/en/#t=GameMaker_Language%2FGML_Reference%2FDrawing%2FParticles%2FParticle_Systems%2Fpart_system_angle.htm)

***

### set_global_space
`.set_global_space(_enable)`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:-------------:|
| _enable| Bool | Whether the system's particles are in global space (true) or not (false)|

Enables setting the particles to global space. By activating this, the particles already created will stay in global space instead of system space.. Equivalent to GM's [part_system_global_space](
https://manual.gamemaker.io/monthly/en/#t=GameMaker_Language%2FGML_Reference%2FDrawing%2FParticles%2FParticle_Systems%2Fpart_system_global_space.htm)

***

### set_super_sampling
`.set_super_sampling(_active, _samples)`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:-------------:|
| _active | Bool | Whether to activate or deactivate supersampling |
| _samples| Real | The amount of samples per regular game step. |

Super sampling allows for slow-down effects of particles by always updating the system several times per frame. There is a performance cost to this.
If active, it will update the system as many times as the `_samples` value. Activating this will turn **off** automatic updates, therefore it needs to be updated via the `.update_system()` method.

***

### update_system
`.update_system([_resample])`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:-------------:|
| _resample | Real | The amount of updates to do in one call. Numbers lower than 1 will only work if the system is super-sampled to that resolution. DEFAULT: 1 |

Similar to GM's [part_system_update](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Drawing/Particles/Particle_Systems/part_system_update.htm) , with the difference that you can resample the system, if that is active. This means you can slow down or speed up your system update.

***

### draw_it
`.draw_it()`

Draws the system. Equivalent to GM's [part_system_drawit](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Drawing/Particles/Particle_Systems/part_system_drawit.htm)

***

### make_asleep
`.make_asleep()`

Makes the system asleep, which means deleting the system index but keeping the properties and the references to the Pulse struct. This reduces performance costs if you have many systems simultaneously. By default the system will wake up when an emitter calls for it. If `wake_on_emit` is turned to `false`, the system will only wake up when explicitly called.

***

### make_awake
`.make_awake([_wake_on_emit])`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:-------------:|
| _wake_on_emit| Bool | Whether to wake the system on emission or not. DEFAULT: True |

Makes the system awake, which means creating a new index and setting the previously saved properties to it.
If `wake_on_emit` is turned to `false`, the system will only wake up when explicitly called.

***

### set_particle_limit
`.set_particle_limit(max_amount,[_sleep_when_empty])`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:-------------:|
| max_amount| Real| The max amount of particles allowed by the system |
| _sleep_when_empty| Bool | Whether to automatically sleep the system when the system is empty of particles (true) or not (false). DEFAULT: True |

Limits the amount of particles sustainable by the system. This is achieved by an internal time source that will adjust the output of the emitters set to this system. Very low limits or very high outputs might provoke an "on/off" effect. The amount of time between checks can be changed in the config file under `__PULSE_DEFAULT_COUNT_TIMER`.

***

### reset
It resets ALL basic values to the Pulse stored values. You can change every system's properties by using the built-in GM particle system functions, but those values can't be read and won't be stored anywhere.
