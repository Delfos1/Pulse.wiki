# Creator

`pulse_emitter([__part_system],[__part_type],[anim_curve])` **constructor**

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| [__part_system]| String or Pulse System Struct  | A Pulse System, or the name as a string if the system has been stored. By default it creates a new system with the default name.|
| [__part_type] | String or Pulse Particle Struct          |  A Pulse Particle, or the name as a string if the particle has been stored. By default it creates a new particle with the default name. |
| [anim_curve ]    | Asset.AnimationCurve          | An animation curve that contains one or all of the following channels: "v_coord" , "u_coord" , "speed", "life" , "orient", "size_x", "size_y" and "frame" . Providing this argument will make the property's distribution set to the animation curve. |

## Member Variables

| Variable name      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| name          | String                        | Name of the emitter. Necessary only if the emitter is stored.|
| part_system   |  Pulse System Struct          | A reference to the System |
| part_type     |   Pulse Particle Struct       | A reference to the Particle |
| stencil_mode  |  Real (Enum)                  |  The stencil can be set to different modes : PULSE_STENCIL.INTERNAL (10) .EXTERNAL (11) .A_TO_B (12) .NONE (13)  |
| form_mode     |  Real (Enum)                  | The form can be set to different modes : PULSE_FORM.PATH (5) .ELLIPSE (6) .LINE (7) |
| path          |   Path Asset or PathPlus Struct        | Contains a reference to a Path asset or to a PathPlus |
| path_res      |   Real                        | Contains the Path resolution |
| path_local    |  Bool                         | Whether the Path is interpreted locally (first point at the emitter's x and y) or not (x and y coordinates at room space) |
| stencil_profile    |  Animation Curve         | An animation curve containing 3 channels, 2 dedicated to the stencil and one dedicated to collisions |
| _channel_01    | Animation Curve Channel      | Animation channel for stencil A |
| _channel_02    | Animation Curve Channel      | Animation channel for stencil B |
| _channel_03    | Animation Curve Channel      | Animation channel for collisions |
| stencil_tween  |    Real                      | A number from 0 to 1 representing the tweening of the stencil A to B |
| radius_external|    Real                      | The external radius of the emitter, measured in pixels from the origin. |
| radius_internal|    Real                      | The internal radius of the emitter, measured in pixels from the origin. |
| edge_external  |    Real                      | The external edge of the emitter, measured in pixels from the origin. |
| edge_internal  |    Real                      | The internal edge of the emitter, measured in pixels from the origin. |
| mask_start     |    Real                      | A number from 0 to 1 representing the start of the mask in the U coordinate|
| mask_end       |    Real                      | A number from 0 to 1 representing the end of the mask in the U coordinate|
| mask_v_start   |    Real                      | A number from 0 to 1 representing the start of the mask in the V coordinate|
| mask_v_end     |    Real                      | A number from 0 to 1 representing the end of the mask in the V coordinate|
| line           |    Array(Real)               | An array [x,y] representing the relative coordinate of the second point of a Line emitter, in pixels from the origin |
| boundary       |   Real (Enum)                 |  |
| alter_direction|  Bool                         | Whether the emitter alters the direction property of the particles (true) or not (false)  |
| x_focal_point  |    Real                       | The x coordinate of the focal point of the emitter, measured in pixels relative to the emitter |
| y_focal_point  |    Real                       | The y coordinate of the focal point of the emitter, measured in pixels relative to the emitter |
| x_scale        |    Real                       | The X axis of the scale of the emitter |
| y_scale        |    Real                       | The Y axis of the scale of the emitter |
| stencil_offset   |    Real                     | A number from 0 to 1 representing the offset for the stencil, in the U axis. |
| direction_range|   Array                       | An array [min,max] where 0 is a degree equivalent to the normal at the spawn point (away from the origin), 90 is transversal and 180 is along the normal towards the origin. Expressed in degrees |
| displacement_map    |   Struct        | Contains a struct with a buffered image to use as a displacement map |
| color_map      |    Struct       | Contains a struct with a buffered image to use as a color map |
| forces         |    Array       | An array containing references to Pulse Forces |
| collisions     |    Array       | An array containing references to any colliding entities |
| is_colliding   |    Bool        | Whether the emitter is colliding or not |
| colliding_entities | Array      | An array containing references to all entities currently colliding with the emitter |
| distr_along_v_coord / u_coord    |  Real(enum)    | Both U and V axis can be distributed in ways other than random: PULSE_DISTRIBUTION.RANDOM (20) .ANIM_CURVE (21)	.EVEN (22) |
| divisions_v / u   |   Real       | When the distribution is even, this variable stores how many divisions per axis there are. |
| divisions_v_offset / _u_offset   |  Real    | A number from 0 to 1  |

# Functions

## Components

### .set_particle_type
`.set_particle_type(_particle)`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:-------------:|
| _particle | Pulse Particle  | The Pulse Particle to use with the emitter |

Changes the Particle of the emitter.

***

### .set_system
`.set_system.(_system)`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:-------------:|
| _system | Pulse System  | The Pulse System to use with the emitter |

Changes the System of the emitter.

***

# Settings and Essential Methods

### .set_default_amount
`.set_default_amount(_amount_request)`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _amount_request| Real |  The default amount of particles requested on each pulse.  | 

Sets the default amount of particles requested on each pulse.

***

### .destroy
`.destroy()`

Destroys all contents of the emitter struct.

***

### .pulse
`.pulse([_amount_request],[x],[y],[_cache])`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _amount_request| Real |  The amount of particles requested on each pulse. By default it uses the `default_amount`  | 
| x | Real |  X coordinate, relative to the system. Default : 0 | 
| y | Real |  Y coordinate, relative to the system. Default : 0 | 
| _cache | Bool |  Whether to emit the particles (false) or to save them to a cache array (true). Default : False | 

Emits the particles in a single burst. The amount of particles may be pre-processed by the system if there is a [limit](https://github.com/Delfos1/Pulse/wiki/04_-Systems-%E2%80%90--Function-List#set_particle_limit) in place.

***

### .draw_debug
`.draw_debug(x,y)`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| x | Real |  X coordinate, relative to the room. | 
| y | Real |  Y coordinate, relative to the room. | 

Draws a few useful indicators, such as the radii, the masks, and the direction rang.

## Form

In Pulse "form" is used to reference the area where the emitter spawns particles. In the case of Pulse, differently from Gm's emitter shape, the form also affects the direction given to the particles.

### .form_path
`.form_path(_path,[_local])`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:-------------:|
| _path| Asset Path or PathPlus | Path asset or a PathPlus to use as the emitter.  |
| _path| Bool | Whether the path is interpreted as local (first point is at the emitter coordinates) or at room space. Default: True |

Sets a path as the form of the emitter. The transversal of a path will go along the curve, from point 0 towards the last point. The normal will point 90 degrees from the transversal ( if point 0 is to the left and point 1 to the right, the normal will go "up").

![GIF](https://i.imgur.com/1MdMOXQ.gif)

***

### .form_line
`.form_line(x_point_b,y_point_b)`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:-------------:|
| x_point_b| Real  | X coordinate of the Point B of the line, RELATIVE to the position of the emitter |
| y_point_b| Real  | Y coordinate of the Point B of the line, RELATIVE to the position of the emitter |

![GIF](https://i.imgur.com/WIkwp55.gif)

Sets the form of the emitter as a line. Point A is the emitter's position. Point B is determined in the arguments, and it is a coordinate RELATIVE to the position of the emitter

***

### .form_ellipse
`.form_ellipse()`

Sets the form of the emitter as an ellipse. It is the default shape of an emitter

***

### .set_radius
`.set_radius(_radius_internal,_radius_external,[_edge_internal],[_edge_external])`

| Argument      | Datatype      | Description      |
| ------------- | ------------- |:-------------:|
| _radius_internal| Real  | The internal radius defines an area in which particles won't spawn, measured in pixels from the origin. An exception for this is in the case of a Path emitter, in which a negative internal radius will extend the emitter's area to the other side of the path. |
| _radius_external| Real  | The external radius defines the area in which particles will spawn. Measured in pixels from the origin |
| [_edge_internal] | Real  | The internal edge represents the internal boundary of the emitter, where particles will be limited to if desired. By default it is equal to the internal radius. |
| [_edge_external]     | Real  | The external edge represents the external boundary of the emitter, where particles will be limited to if desired. By default it is equal to the external radius. |

The radius defines the area in which particles are created, while the edge defines the area where the particles may be forced to stop or die.
In a path or a line, a negative internal edge will extend the area where particles are created to the other side of the line.
The radii don't act as masks, the extension between the external radius and the internal one is considered to be the whole extension of the emitter.

| Illustration | Description|
| ------------- |:-------------:|
|![GIF](https://i.imgur.com/iiyaBvn.gif)| An elliptical emitter with an internal radius bigger than 0 and the internal edge at 0. Notice the "feathering" effect |
|![GIF](https://i.imgur.com/Wvn3p3n.gif)| An elliptical emitter with an internal edge equal to the internal radius and a speed boundary. Notice the hard edge.|
|![GIF](https://i.imgur.com/6Xh6Tfg.gif)| An elliptical emitter with an external edge larger than its external radius. |

***

### .set_boundaries
`.set_boundaries(_mode)`

| Argument      | Datatype      | Description      |
| ------------- | ------------- |:-------------:|
| _mode| Real (enum)  | The mode used to cull or modify the particles that go beyond the boundary edge of the emitter. Must be one of the following: 	PULSE_BOUNDARY.NONE	(40),	SPEED(41), LIFE(42), FOCAL_SPEED(43), FOCAL_LIFE(44) |

There are essentially two modes to alter particles so they conform to the boundaries of the emitter:
1. Life : Will alter the life of the particle so it dies at the boundary.
2. Speed : Will change the speed of the particle so it dies at the boundary. It won't change the acceleration of the particle, as that is a Live property.

Having acceleration, direction change or gravity will make the boundary less effective. The `FOCAL` variants only work when the particle is travelling **towards** the [Focal Point](https://github.com/Delfos1/Pulse/wiki/03A_-Emitters-%E2%80%90-Function-list#set_focal_point), to stop them there.

| Boundary Life | Boundary Speed | Description|
| ------------- | ------------- |:-------------:|
|![GIF](https://i.imgur.com/wghPaZ5.gif)|![GIF](https://i.imgur.com/2omWUc6.gif)| Notice that in Boundary Life the speed is constant but the particles are shorter lived as the approach the boundary, while in the other one the particles slow down but last the same amount of time |

***

### .set_scale
`.set_scale([_scalex],[_scaley])`

| Argument      | Datatype      | Description      |
| ------------- | ------------- |:-------------:|
| [_scalex]| Real  | A number from 0 to 1. Defines the start of the mask along the V axis |
| [_scaley]| Real  | A number from 0 to 1. Defines the end of the mask along the V axis |

| Illustration | Description|
| ------------- |:-------------:|
|![GIF](https://i.imgur.com/sW1fZnp.gif)| Emitter being scaled on different axis |

***

### .set_stencil
`set_stencil.(__ac_curve,__ac_channel,_mode=PULSE_STENCIL.EXTERNAL,[_to_channel]=false)`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:-------------:|
| __ac_curve | Asset Animation Curve  | An Animation curve |
| __ac_channel| String or Real  | Channel's string name or number |
| [_mode] | Real (enum)  | The mode in which the curves will tween. It must be an enum of PULSE_STENCIL: INTERNAL, EXTERNAL, A_TO_B	, or NONE	. DEFAULT : A_TO_B . DEFAULT: PULSE_STENCIL.EXTERNAL |
| [_to_channel] | Bool  | There are two channels, A (false) or B (true). DEFAULT: False |

| Illustration | Description|
| ------------- |:-------------:|
|![GIF](https://i.imgur.com/mF18Xda.gif)| Stencil Exterior in the shape of a triangle |
|![GIF](https://i.imgur.com/wDokjlm.gif)| Stencil A to B, a square on the outside and a triangle on the inside |

***

### .set_stencil_tween
`.set_stencil_tween(_tween)`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:-------------:|
| _tween| Real  | A number from 0 to 1. Any lower or higher values will be automatically wrapped around |

Sets the tween to be applied between Stencils A and B

| Illustration | Description|
| ------------- |:-------------:|
|![GIF](https://i.imgur.com/ZmCjkd9.gif)| Stencil Exterior Tweening from a Square to a Triangle|

***
	
### .set_stencil_offset
`.set_stencil_offset(_offset)`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:-------------:|
| _offset       | Real  | A number from 0 to 1. Any lower or higher values will be automatically wrapped around |

Sets the offset of the stencils along the U axis.

| Illustration | Description|
| ------------- |:-------------:|
|![GIF](https://i.imgur.com/YZIIjnU.gif)| Stencil being offset|

***

### .set_u_mask
`.set_u_mask(_mask_start,_mask_end)`

| Argument      | Datatype      | Description      |
| ------------- | ------------- |:-------------:|
| _mask_start   | Real  | A number from 0 to 1. Defines the start of the mask along the U axis |
| _mask_end     | Real  | A number from 0 to 1. Defines the end of the mask along the U axis |

Sets the mask on the U axis. A mask defines a range in which particles can spawn.

| Illustration | Description|
| ------------- |:-------------:|
|![GIF)](https://i.imgur.com/afS6KAK.gif)| U mask changing on an elliptical emitter|


***

### .set_v_mask
`.set_v_mask(_mask_start,_mask_end)`

| Argument      | Datatype      | Description      |
| ------------- | ------------- |:-------------:|
| _mask_start   | Real  | A number from 0 to 1. Defines the start of the mask along the V axis |
| _mask_end     | Real  | A number from 0 to 1. Defines the end of the mask along the V axis |

Sets the mask on the V axis. A mask defines a range in which particles can spawn.

| Illustration | Description|
| ------------- |:-------------:|
|![GIF)](https://i.imgur.com/eRd9uH9.gif)| V mask changing on an elliptical emitter|

***

### .set_mask_spread
`.set_mask_spread(_direction, _spread_angle)`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:-------------:|
| _direction    | Real  | Defines the direction of the U mask in an elliptical emitter, in degrees. |
| _spread_angle | Real  | Defines the spread of the U mask in an elliptical emitter, in degrees. |

A convenience function made for elliptical emitters, although it will work on any mask in the U axis. It takes a degree `direction` and a total spread angle and calculates where the start and end of the mask is automatically.
## Direction alteration

***

### .set_direction_range	
`.set_direction_range(_direction_min,[_direction_max])`

| Argument      | Datatype      | Description      |
| ------------- | ------------- |:-------------:|
| _direction_min| Real  | An angle where 0 is a degree equivalent to the normal at the spawn point (away from the origin), 90 is transversal and 180 is along the normal towards the origin. Expressed in degrees |
| [_direction_max]| Real  | An angle where 0 is a degree equivalent to the normal at the spawn point (away from the origin), 90 is transversal and 180 is along the normal towards the origin. Expressed in degrees. By Default it is equal to the minimum. |

The direction range determines the direction relative to the normal that the particles will take. This means that 0 is a degree equivalent to the normal at the spawn point (away from the origin), 90 is transversal and 180 is along the normal towards the origin, etc.
The min/max range is random.

| Illustration | Description|
| ------------- |:-------------:|
|![GIF)](https://i.imgur.com/UEpXDbt.gif)|Emitter with a direction of 0 (Following the normal)|
|![GIF](https://i.imgur.com/49BYTCL.gif)| Emitter with a direction of 90 (Following the transversal) |
|![GIF](https://i.imgur.com/8UWet6E.gif)| Emitter with a direction of 180 (inwards) |

***

### .set_focal_point
`.set_focal_point(_x,_y)`

| Argument      | Datatype      | Description      |
| ------------- | ------------- |:-------------:|
| _x     | Real  | X coordinate relative to the emitter's position |
| _y     | Real  | Y coordinate relative to the emitter's position |

Setting the focal point to anything but `0,0` will activate the property, which changes the normal/transversals of the emitter to the focal point's coordinate. In an ellipse this can look just as the "center" of the emitter moving around. In a Path or Line emitter it will completely change the direction of the particles.

| Illustration | Description|
| ------------- |:-------------:|
|![GIF](https://i.imgur.com/K3gfqgj.gif)| Focal point at Y-150 with direction 0 |
|![GIF](https://i.imgur.com/WU2FW2u.gif)| Focal point at Y-150 with direction 90 |
|![GIF](https://i.imgur.com/N9qJ182.gif)| Focal point at Y-200 with direction 180 and Boundary set to Focal Life|
|![GIF](https://i.imgur.com/4FtwYaM.gif)| Focal point changing on a path emitter|


***


## Distributions

All of the distributions are taken as a range between their min and max values and the min and max values of the property they are altering. This relation is linear, unless an animation curve is supplied.
An animation curve can be supplied without a link, in which case it will modulate the randomness.
The weight acts as a percentage for the input distribution. It can be set to negative to invert the relationship between the distribution and the property. It can also be an array [0,0,0,0] for Displacement and Color Maps, one weight for each color channel [r,g,b,a].

***

### .set_distribution_u
`.set_distribution_u([_mode],[_input])`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:----------------:|
| [[_mode]]| Real(enum) | Distribution mode. It can be PULSE_DISTRIBUTION.ANIM_CURVE or PULSE_DISTRIBUTION.EVEN . Default: .PULSE_DISTRIBUTION.RANDOM  |
| [_input]| Array or Real | If mode is Anim_curve or Linked, supply an array containing [curve,channel], with the channel as a real or a string. If mode is Even, supply an integer. |

Sets the type of distribution for the U coordinate of the particles. 

***

### .set_distribution_u_offset
`.set_distribution_u_offset(_offset)`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:----------------:|
|_offset | Real | Number between 0 and 1, sets the offset for the Even Distribution on the U axis.|

Changes the offset of the U distribution, if it is set to Even.

***

### .set_distribution_v
`.set_distribution_v([_mode],[_input])`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:----------------:|
| [[_mode]]| Real(enum) | Distribution mode. It can be PULSE_DISTRIBUTION.ANIM_CURVE or PULSE_DISTRIBUTION.EVEN . Default: .PULSE_DISTRIBUTION.RANDOM  |
| [_input]| Array or Real | If mode is Anim_curve or Linked, supply an array containing [curve,channel], with the channel as a real or a string. If mode is Even, supply an integer. |

Sets the type of distribution for the V coordinate of the particles. 

***

### .set_distribution_v_offset
`.set_distribution_v_offset(_offset)`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:----------------:|
|_offset | Real | Number between 0 and 1, sets the offset for the Even Distribution on the V axis.|

Changes the offset of the V distribution, if it is set to Even.

***

### .set_distribution_speed
`.set_distribution_speed([_curve],[_link_to],[_weight])`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:----------------:|
| [_curve]| Array | Supply an array containing [curve,channel], with the channel as a real or a string, or leave undefined to not assign a curve. |
| [_link_to]| Real(enum)| Requires one of the following: PULSE_LINK_TO.U_COORD(50), .V_COORD(51), .PATH_SPEED(52), .DIRECTION(54), DISPL_MAP(55), .NONE(57). Default: PULSE_LINK_TO.NONE |
| [_weight]| Real or Array | Defines the intensity of the distribution set. For Displacement Maps, it allows to set different weights for different colors, with an array size 4. |

Sets the type of distribution for the speed of the particles. 

***

### .set_distribution_life
`.set_distribution_life([_curve],[_link_to],[_weight])`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:----------------:|
| [_curve]| Array | Supply an array containing [curve,channel], with the channel as a real or a string, or leave undefined to not assign a curve. |
| [_link_to]| Real(enum)| Requires one of the following: PULSE_LINK_TO.U_COORD(50), .V_COORD(51), .PATH_SPEED(52), .SPEED(53), .DIRECTION(54), DISPL_MAP(55), .NONE(57). Default: PULSE_LINK_TO.NONE |
| [_weight]| Real or Array | Defines the intensity of the distribution set. For Displacement Maps, it allows to set different weights for different colors, with an array size 4. |

Sets the type of distribution for the life of the particles. 

***

### .set_distribution_orientation
`.set_distribution_orientation([_curve],[_link_to],[_weight])`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:----------------:|
| [_curve]| Array | Supply an array containing [curve,channel], with the channel as a real or a string, or leave undefined to not assign a curve. |
| [_link_to]| Real(enum)| Requires one of the following: PULSE_LINK_TO.U_COORD(50), .V_COORD(51), .PATH_SPEED(52), .SPEED(53), .DIRECTION(54), DISPL_MAP(55), .NONE(57). Default: PULSE_LINK_TO.NONE |
| [_weight]| Real or Array | Defines the intensity of the distribution set. For Displacement Maps, it allows to set different weights for different colors, with an array size 4. |

Sets the type of distribution for the orientation of the particles. 

***

### .set_distribution_size
`.set_distribution_size([_curve],[_link_to],[_weight])`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:----------------:|
| [_curve]| Array | Supply an array containing [curve,channel], with the channel as a real or a string, or leave undefined to not assign a curve. |
| [_link_to]| Real(enum)| Requires one of the following: PULSE_LINK_TO.U_COORD(50), .V_COORD(51), .PATH_SPEED(52), .SPEED(53), .DIRECTION(54), DISPL_MAP(55), .NONE(57). Default: PULSE_LINK_TO.NONE |
| [_weight]| Real or Array | Defines the intensity of the distribution set. For Displacement Maps, it allows to set different weights for different colors, with an array size 4. |

Sets the type of distribution for the size of the particles. 

***

### .set_distribution_frame
`.set_distribution_frame([_curve],[_link_to],[_weight])`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:----------------:|
| [_curve]| Array | Supply an array containing [curve,channel], with the channel as a real or a string, or leave undefined to not assign a curve. |
| [_link_to]| Real(enum)| Requires one of the following: PULSE_LINK_TO.U_COORD(50), .V_COORD(51), .PATH_SPEED(52), .SPEED(53), .DIRECTION(54), DISPL_MAP(55), .NONE(57). Default: PULSE_LINK_TO.NONE |
| [_weight]| Real or Array | Defines the intensity of the distribution set. For Displacement Maps, it allows to set different weights for different colors, with an array size 4. |

Sets the type of distribution for the frame of the particles' sprite. Min and Max are the current sprite's first and last frames.

***

### .set_distribution_color_mix
`.set_distribution_color_mix( _color_A, _color_B,_curve,[_link_to],[_weight],[_color_mode])`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:----------------:|
| _color_A| Color | Color A |
| _color_B| Color | Color B |
| [_curve]| Array | Supply an array containing [curve,channel], with the channel as a real or a string, or leave undefined to not assign a curve. |
| [_link_to]| Real(enum)| Requires one of the following: PULSE_LINK_TO.U_COORD(50), .V_COORD(51), .PATH_SPEED(52), .SPEED(53), .DIRECTION(54), DISPL_MAP(55), COLOR_MAP(56), .NONE(57). Default: PULSE_LINK_TO.NONE |
| [_weight]| Real or Array | Defines the intensity of the distribution set. For Displacement Maps, it allows to set different weights for different colors, with an array size 4. . DEFAULT: 1 |
| [_color_mode]| Real(enum) |  It can be PULSE_COLOR.A_TO_B_HSV , PULSE_COLOR.A_TO_B_RGB or PULSE_COLOR.COLOR_MAP. PULSE_COLOR.NONE by default |

Overrides the coloring for the particles using two colors and linking them to another property. The modes that can be used are RGB, HSV or Color Map. RGB will interpolate the color channels, HSV will interpolate the Hue, Saturation and Value of the colors provided. `COLOR_MAP` will read color information from a previously loaded Color Map and lerp that with Color A, depending on the weight (A == 0, Color Map == 1). `COLOR_MAP` will also alter the size of the particle depending on the alpha from the Color Map and the weight ( size unchanged == 0, Color Map Alpha == 1)

| Illustration | Description|
| ------------- |:-------------:|
|![GIF](https://i.imgur.com/2KiG3pE.gif)| A linear emitter using the COLOR_MAP mode to sample pixels from a previously loaded color map. |

***

## Displacement Maps

### .set_diplacement_map
`.set_diplacement_map(_map)`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:----------------:|
| _map          | Sprite Buffer | Buffered sprite created using buffer_from_sprite() or buffer_from_surface() or Dragonite's Macaw  |

Sets a sprite to be used as a displacement map.

***

### .set_color_map
`.set_color_map(_map)`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:----------------:|
| _map          | Sprite Buffer | Buffered sprite created using buffer_from_sprite() or buffer_from_surface() or Dragonite's Macaw  |

Sets a sprite to be used as a color map.

***

## Forces

### .add_force
`.add_force(_force)`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:----------------:|
| _force| Pulse Force | A local or global Pulse Force  |

Adds a force to the current emitter. Force must be a Pulse Force

***

### .remove_force
`.remove_force(_force)`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:----------------:|
| _force| Pulse Force | A local or global Pulse Force  |

Removes a force already applied to the current emitter. Force must be a Pulse Force

***

## Collisions

### .add_collisions
`.add_collisions(_object)`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:----------------:|
| _object       | Multiple      | Can be an object, instance, tile or any valid ID that can be used in GM's collision functions  |

Adds a collision element to be checked by the collision function.

***

### .remove_collisions
`.remove_collisions(_object)`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:----------------:|
| _object       | IDs           | Can be an object, instance, tile or any valid ID that can be used in GM's collision functions  |

Removes a collision element that was added previously

***

### .check_collisions
`.check_collisions(x,y,_collision_obj=collisions, _occlude = true, _prec = false , _rays = 32 )`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:----------------:|
| x             | Real          | X room coordinate to use to check for the collision.   |
| y             | Real          | Y room coordinate to use to check for the collision.  |
| [_collision_obj]   | IDs      | Objects to check for the collision. Any collideable element that can regularly be an argument for collision functions, or can be left blank to use the internal emitter list.  |
| [_occlude ]   | Bool          | Whether the collision will affect the emitter (true) or not (false). DEFAULT: True  |
| [_prec ]      | Bool          | Whether the collision is precise (true, slow) or not (false, fast). DEFAULT: False |
| [_rays ]      | Real          | Amount of rays emitted to create a stencil collision. More rays make for a more precise emitter shape. . DEFAULT: 32 |

Checks for collisions with the emitter and can generate a modified stencil which adapts to colliding objects. Returns an array that contains the IDs of all colliding instances .
