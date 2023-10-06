# Creating and Using Image Maps

In Pulse you can use buffered sprites to affect Particles in different ways.

## How to create Image Maps

First you need to create the buffer. For that you have to use the provided `buffer_from_sprite(_sprite,_subimage)` or `buffer_from_surface(_surface)` functions in the Draw event of an instance (usually the same as the one emitting) in this way:

`image_map = buffer_from_sprite(spr_name,0)`

You can also use the results of Dragonite's _Macaw_ , which generates a random Fractal Noise texture, as Pulse's function was built around being compatible with it (which is why the buffer is internally called "noise").

## How to use the maps with Pulse

Once this is created, we need to add it to Pulse.
An emitter has two slots for maps: a displacement map and a color map.

Displacement Maps use the color information of the image to alter the following properties of a particles: position, size, speed, orientation, life and  color. While Color Maps only affect color.

You set them by using:

`set_displacement_map(image_map)`

`set_color_map(image_map)`

Maps have their own property setters that you can use like this:

`emitter.displacement_map.set_size(1,[1,5],[0,0,0,1])`

# UV Settings

Once you have a map loaded in, you can modify the way it is used by Pulse without changing the buffer. You can do so with the following functions:

`set_uv_scale(u,v)`

`set_offset(x,y)`

These can be modified at runtime with almost no overhead, and can be very useful for generating moving effects or providing alternate versions of the effect without loading another image.

# Displacement Maps

Displacement Maps are intended to modify all properties of particles.

## Function list

### Property setters

All property setters work with the same arguments:

(_weight,_range=[0,1],_RGBA=[1,1,1,1])

The weight argument establishes the influence over the particle. The range establishes the min and max values, and the RGBA establishes the influence of each channel on the property.
The available properties are:

* set_position

* set_size

* set_speed

* set_orientation

* set_life

### Color setter

* set_AB_color

> (_color_A,_color_B,_color_mode= PULSE_COLOR.A_TO_B_RGB,_blend=1)

*set_color_map(_blend)

Color has some differences from the rest. For AB colors you can only use two colors that will interpolate from one to the other.
The first 2 arguments must be colors, either the GM constants or a hex number. The color modes available are `PULSE_COLOR.A_TO_B_RGB` and `PULSE_COLOR.A_TO_B_HSV`. HSV values will be extracted from the colors provided.

blend is the mix amount between the particle and the color. Essentially, it mixes it with white.

You can also use the displacement color as a color map, which will work the same as a pure Color Map.


# Color Maps

Color Maps are intended to color each particle as its corresponding pixel in an image. This uses a different particle function that doesn't allow evolution (which means, the color is the same all through the particle's life). The only option available is blend, which you can set by `set_color_map(_blend)` or simply by changing the map's variable `color_blend`, like this:

`emitter.color_map.color_blend=.5`
