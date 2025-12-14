# Creating Forces and Applying them

Forces are area modifiers that alter one or several emitters. The direction of the particles is influenced **at birth** by the proximity to forces.  
They need to be created before being assigned to one or several emitters:

```gml
my_force = new pulse_force(10,-20,180,PULSE_FORCE.POINT,.5)

emitter.add_force(my_force)
```

By default all forces are local ( their position is relative to the emitter ) and infinite (there's no falloff to their influence).

# Creator

`pulse_force(_x,_y,_direction,[_type],[_strength],[_weight],[_local])` **constructor**

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _x            | Real          | X coordinate relative to the emitter or room space |
| _y            | Real          | Y coordinate relative to the emitter or room space |
| _direction    | Real          | Direction of the force, in degrees   |
| _type         | Enum PULSE_FORCE       | The type of force. Can be either PULSE_FORCE.DIRECTION or PULSE_FORCE.POINT. Direction will apply the same direction modifier throughout the force's area, Point will apply the transversal from the center of the force, using the direction as a modifier of that transversal  |
| _strength  | Real          | Strength of the force, in pixels. Default: 1 |
| _weight| Real          |  Amount that this force will influence the particle, from 0 to 1. Default: 1 |
| _local | Bool          | Whether the force is placed in relation to the emitter (true) or in room space (false)   |

## Member Variables

| Variable name      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| x |  Real | X coordinate relative to the emitter or room space |
| y |  Real | Y coordinate relative to the emitter or room space |
| type |  Enum PULSE_FORCE | The type of force. Can be either PULSE_FORCE.DIRECTION or PULSE_FORCE.POINT. Direction will apply the same direction modifier throughout the force's area, Point will apply the transversal from the center of the force, using the direction as a modifier of that transversal  |
| range |  Enum PULSE_FORCE.RANGE | The range of the Force. Can be RADIAL ( influences within a radius), DIRECTIONAL (influences within a square) or INFINITE. |
| direction |  Real | Direction of the force, in degrees |
| strength |  Real | Strength of the force, in pixels|
| weight |  Real | Amount that this force will influence the particle, from 0 to 1.|
| vec |  Array | Vector directions used for calculation. |
| local |  Bool| Whether the force is placed in relation to the emitter (true) or in room space (false) |
| north | Real  | The limit of the force towards the 'top'. -1 equals infinite |
| south | Real  | The limit of the force towards the 'bottom'. -1 equals infinite  |
| east  | Real  | The limit of the force towards the 'left'. -1 equals infinite  |
| west | Real  | The limit of the force towards the 'right'. -1 equals infinite  |
| radius | Real  | Radius of the force, in pixels |

# Function List

### .set_range_directional
`.set_range_directional([_north],[_south],[_east],[_west])`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:-------------:|
| _north | Real  | The limit of the force towards the 'top'. Default: -1 (infinite) |
| _south | Real  | The limit of the force towards the 'bottom'. Default: -1 (infinite) |
| _east  | Real  | The limit of the force towards the 'left'. Default: -1 (infinite) |
| _west | Real  | The limit of the force towards the 'right'. Default: -1 (infinite) |

Sets the range of the force to directional.

### .set_range_radial
`.set_range_radial(_radius)`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:-------------:|
| _radius | Real  | Radius of the force, in pixels |


Sets the range of the force to radial.

### .set_range_infinite
`.set_range_infinite()`

Sets the range of the force to infinite. Infinite ranges don't have any falloff in their influence.

### .set_direction
`.set_direction(_direction)`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:-------------:|
| _direction | Real  | Direction of the force in degrees |

Sets the direction of a force.

### .set_strength
`.set_strength(_strength)`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:-------------:|
| _strength| Real  | Strength of the force in pixels |

Sets the strength of a force.

### .set_type
`.set_type(_type)`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:-------------:|
| _type  | Enum PULSE_FORCE | The type of force. Can be either PULSE_FORCE.DIRECTION or PULSE_FORCE.POINT. Direction will apply the same direction modifier throughout the force's area, Point will apply the transversal from the center of the force, using the direction as a modifier of that transversal  |

Sets the type of a force.