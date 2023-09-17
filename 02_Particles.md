# What are Particles

Particles are the single, individual element that constitutes a particle effect.
In GM, particles contain all the information required by the effect (life, speed, orientation, direction, etc), not only its visual components (sprite, color, alpha).
**Pulse **hi-jacks some of these properties to create more advanced effects. Only a few of these properties can be changed per each emitted particle, while other properties change for _every _particle (even the ones already emitted) at once.
I will refer to these as "_launch_" and "_live_" properties.
Any property that has minimum and maximum values is a _launch_ property. Some properties, such as speed, are mixed: The _launch_ state is the starting speed, but the acceleration and the wiggle are _live_.

## The launch struct

After processing all the conditions from the emitter, Pulse passes down a struct to _each_ particle created, containing all the necessary information for it to be emitted.
It is in my development plan to provide handy ways of using that information to do a dynamic swapping of several particles and systems to handle depth, sprites, colors, etc, in more advanced ways that are not natively supported.
But that doesn't exist at the moment. Instead, there is `prelaunch(_struct){}`. This allows you the user to use that launch struct in any way you deem necessary.
This is what is passed on to a particle:


var launch_struct ={

		u_coord				:u_coord,	//Gets passed to the struct but not to the particle
		v_coord				:v_coord,	
		_life				:__life,
		_speed				:_speed,
		x_origin			:x_origin,      //The room position the particle will be launched from
		y_origin			:y_origin,
		dir				:dir,
		_orient				:_orient,
		_size				:_size,
		part_system_index		:part_system.index,
		particle_index			:part_type.index,
		r_h				: r_h,               // The RGB or HSV information from a displacement or color map, if it exists
		g_s				: g_s,
		b_v				: b_v,
		color_mode			: map_color_mode, //The color mode of the map
}

Please notice that is very likely to have big changes regarding content, naming, and structuring of the launch struct in future versions, both for performance and for additional functionality.

# Creating Particles in Pulse

Particles in Pulse can be created while creating an emitter, just by writing a name as a string
 
`emitter = new pulse_local_emitter("system","particle")`

Or you can leave it empty to generate a particle named with the default name as in the config file.

You can also create a particle by using
`particle = pulse_make_particle("particle_name")`

All of these option are analogous and create a particle struct in Pulse's global variable `global.pulse`.
To access a particle created with a string only, you can use
`global.pulse.part_types.particle_name`
or 
`emitter.part_type`

## Instance Particles

Pulse provides the option of using objects as Particles. When emitting these instance particles, you will create whatever number of instances, exactly the same as you would normal particles, only that you can change the code inside them as you would do with any object. This allows for more "complex" or dynamic behaviour such as bouncing, collisions, or more complex simulations if you are into that. Pulse will only provide the launch numbers, just as it does with everything else, and it's up to you to write what to do with them.

To make them you **must **declare them on their own, as such:
`particle = pulse_make_instance_particle(o_particle_example,"particle_name")`

The object **o_particle_example** would contain:

` Create Event
steps = 0;
direction= dir
speed= _speed
gravity_direction = _gravity[0]
gravity= _gravity[1]
`


`Step Event
steps++
if steps >= __life instance_destroy()
`


## Cloning Particles

You can also clone a previously existing Pulse particle by using

`pulse_clone_particle(__name,__new_name=__name)`

Note that if you don't provide a new name, the particle will be named as the one being cloned + "_copy". If you do this more than once with the same particle, it will have some unintended behaviour (either overwrite or something else).

## Using native GM's Particle Assets

The last option for creating particles is to convert them from a particle asset you have created in the native GM Particle Editor.

`pulse_convert_particles(part_system)`

This will create the particles contained within the system, and name them after the emitters they are contained in.
Note that the system and emitter are not currently converted. Also be aware that the internal formatting of the asset changes every time there are updates to the particle systems in GM, so it might not always be operative.

# Destroying Particles

To destroy a particle simply use

`pulse_destroy_particle("particle_name")`
or `pulse_destroy_all()` if you want to completely clear Pulse.

Destroying a particle will remove it from the global.pulse struct and it will destroy the index particle itself.
It's recommended that you do this when you no longer need a specific particle (although, from my tests, having too many particles won't impact performance, but it will impact memory).

