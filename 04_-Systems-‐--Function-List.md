# Function list

These are the functions contained within any singular System struct. They are used to set different kind of properties. You use them like this:

```gml

// from a variable referencing a stored system or a local system

system_local_var.set_update(false).set_draw(false)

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

### set_update
`.set_update(_auto)`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:-------------:|
| _auto| Bool | Whether the system updates with every step automatically (true) or not (false) |

Sets whether the system is updating automatically every step or not. By default this is true.
Equivalent to GM's [part_system_automatic_update](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Drawing/Particles/Particle_Systems/part_system_automatic_update.htm)

### set_draw
`.set_draw(_auto)`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:-------------:|
| _auto| Bool | Whether the system draws with every step automatically (true) or not (false) |

Sets whether the system is drawing automatically every step or not. By default this is true.
Equivalent to GM's [part_system_automatic_draw](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Drawing/Particles/Particle_Systems/part_system_automatic_draw.htm)

### set_layer
> (_layer)

Equivalent to GM's [part_system_layer](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Drawing/Particles/Particle_Systems/part_system_layer.htm)

### set_draw_oldtonew
> (_bool)

Equivalent to GM's [part_system_draw_order](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Drawing/Particles/Particle_Systems/part_system_draw_order.htm)

### set_position
> (_x,_y)

Equivalent to GM's [part_system_position](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Drawing/Particles/Particle_Systems/part_system_position.htm)

### set_super_sampling
> (_active, _samples)

If active, it will update the system as many times as the _samples value. Activating this will turn **off** automatic updates, as you need to control the sampling of the update.

### reset
It resets ALL basic values to the Pulse stored values. You can change every system's properties by using the built-in GM particle system functions, but those values can't be read and won't be stored anywhere.

***

### update_system
> (_resample=1)

Similar to GM's [part_system_update](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Drawing/Particles/Particle_Systems/part_system_update.htm) , with the difference that you can resample the system, if that is active. This means you can slow down or speed up your system update.

### draw_it
Equivalent to GM's [part_system_drawit](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Drawing/Particles/Particle_Systems/part_system_drawit.htm)

### make_asleep

Makes the system asleep, which means deleting the system index but keeping the properties and the references to the Pulse struct

### make_awake

Makes the system asleep, which means creating a new index and setting the previously saved properties to it.

