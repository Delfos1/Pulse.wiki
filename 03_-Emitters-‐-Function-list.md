# Creator

pulse_local_emitter(__part_system=__PULSE_DEFAULT_SYS_NAME,__part_type=__PULSE_DEFAULT_PART_NAME,_radius_external=50,anim_curve = undefined)

# Important Properties

force_to_edge
alter_direction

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