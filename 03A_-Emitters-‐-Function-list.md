# Creator

`pulse_emitter([__part_system],[__part_type],[anim_curve])` **constructor**

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| [__part_system]| String or Pulse System Struct  | A pulse System, or the name as a string if the system has been stored. By default it creates a new system with the default name.|
| [__part_type] | String or Pulse Particle Struct          |  pulse Particle, or the name as a string if the particle has been stored. By default it creates a new particle with the default name. |
| [anim_curve ]    | Asset.AnimationCurve          | n animation curve that contains one or all of the following channels: "v_coord" , "u_coord" , "speed", "life" , "orient", "size_x", "size_y" and "frame" . Providing this argument will make the property's distribution set to the animation curve. |

# Member Variables

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| name        | Path asset or Polyline array  | PathPlus that the instance will be following|
| part_system    |           |  |
| part_type    |           |  |
| stencil_mode    |           |  |
| form_mode     |           |  |
| path    |           |  |
| path_res    |           |  |
| path_local    |           |  |
| stencil_profile    |           |  |
| _channel_01    |           |  |
| _channel_01    |           |  |
| _channel_01    |           |  |
| stencil_tween    |           |  |
| radius_external    |           |  |
| [xrelative]    |           |  |
| [xrelative]    |           |  |
| [xrelative]    |           |  |
| [xrelative]    |           |  |
| [xrelative]    |           |  |
| [xrelative]    |           |  |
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