# Creator

`pulse_emitter([__part_system],[__part_type],[anim_curve])` **constructor**

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| [__part_system]| String or Pulse System Struct  | A Pulse System, or the name as a string if the system has been stored. By default it creates a new system with the default name.|
| [__part_type] | String or Pulse Particle Struct          |  A Pulse Particle, or the name as a string if the particle has been stored. By default it creates a new particle with the default name. |
| [anim_curve ]    | Asset.AnimationCurve          | An animation curve that contains one or all of the following channels: "v_coord" , "u_coord" , "speed", "life" , "orient", "size_x", "size_y" and "frame" . Providing this argument will make the property's distribution set to the animation curve. |

# Member Variables

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| name          | Path asset or Polyline array  | PathPlus that the instance will be following|
| part_system   |  Pulse System Struct          | A reference to the System |
| part_type     |   Pulse Particle Struct       | A reference to the Particle |
| stencil_mode  |                               |  |
| form_mode     |  Real (Enum)                  |  |
| path          |   Path Asset or PathPlus Struct        |  |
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
| x_focal_point  |    Real                       |  |
| y_focal_point  |    Real                       |  |
| x_scale    |           |  |
| y_scale    |           |  |
| stencil_offset   |           |  |
| direction_range	    |           |  |
| [xrelative]    |           |  |
| [xrelative]    |           |  |
| [xrelative]    |           |  |

# Emitter Settings

set_stencil(__ac_curve,__ac_channel,_channel=-1,_mode=PULSE_STENCIL.EXTERNAL)
set_tween_stencil(__ac_curve_a,_ac_channel_a,__ac_curve_b,_ac_channel_b,_mode=PULSE_STENCIL.A_TO_B)	
set_stencil_offset(_offset)
set_mask(_mask_start,_mask_end)
set_radius(_radius_internal,_radius_external)
set_direction_range(_direction_min,_direction_max)	
even_distrib(_along_u=true,_divisions_u=1,_along_v=true,_divisions_v=1)
set_transform(_scalex=scalex,_scaley=scaley)

set_focal_point(_x,_y)
set_displacement_map(_map)
set_color_map(_map,_blend=1)

# Form

form_path(_path)
form_line(x_point_b,y_point_b)

# Distributions

set_distribution_speed(anim_curve,channel)
set_distribution_life(anim_curve,channel)
set_distribution_u(anim_curve,channel)
set_distribution_v(anim_curve,channel)

# Forces
add_local_force(_force)
remove_local_force(_force)

# Emit (Burst)

pulse(_amount_request,x,y,_cache=false)
pulse_from_cache(_amount,x,y,_cache)

# Others

draw_debug(x,y)