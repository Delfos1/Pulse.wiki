# 01_ Form : the coordinate space where particles are spawned

To differentiate from native GM's "emitter shapes" (and also "particle shapes") I have called this the form of an emitter.
The form of a Pulse emitter determines the location and implied direction a particle will have.
There are 3 types of forms:
1. **Ellipse**

This is the most simple form. It consists of a center coordinate (the point of emission), an inner radius and an outer radius.
For example, a radius of (0,50) would result on a filled circle. A radius of (20,50) is a donut shape. A radius of (50,50) is an outlined circle (or a very thin donut).
There is no function associated with making an ellipse, as it is the most basic form, but if for some reason you need to change from other form into an ellipse dynamically at runtime, you can do:

`emitter.form_mode = PULSE_FORM.ELLIPSE`

And you can change its radius with

`emitter.set_radius(0,50) // (inner or minimum radius, outer or maximum radius)`

***

2. **Line**

The line form requires establishing a second point, relative to the point of emission. It can also have a radius, which effectively makes this form work as a rectangle of any proportion and angle. You can use a negative inner radius for different effects.
You can set it with

`emitter.form_line(x,y)`


***

3. **Path**

The path form uses a path asset created in GameMaker, either in the IDE or dynamically in code. Again, radius works as the thickness of the line.
You can set it with

`emitter.form_path(path asset)`

A path can be either in the room, generated at runtime or as an asset.
In the future, you will be able to use the _speed_ property of the curve to alter the particle in any way you want.


## 02_ Masks

Masks are a property that allows you to select and change dynamically **where** you want your particles to be generated, within the chosen form.
The value they require is normalized, meaning it goes from 0 to 1, and it works only in the **u axis** (or, if you would like to think of a line form that goes from left to right, the x axis).

`emitter.set_mask(0,.5)`

_(This will make a mask that uses from the start to the middle of the form)_

Here are some GIFs to show how the UV coordinate space works in different forms.

[Examples]

# 03_ Stencils

"Stencils" are similar to masks, acting on the V coordinate. But, instead of _trimming_ the values, they _compress_ the V space. Stencils are set with : 

`emitter.set_stencil(animation_curve,animation_curve_channel,channel,mode)`

This takes a single channel from an animation curve, which must be limited from 0 to 1. This curve is "stretched over" the form, such as this curve will produce this shape:

![Star Animation Curve](https://i.imgur.com/hdQHdGJ.png)![Star Shape](https://i.imgur.com/xck6IIt.png)

You can assign two different modes to a single stencil: Internal and External, which they apply to either the internal (min) radius or the external (max) radius.

A stencil can be moved around the form using the offset property:

`emitter.set_stencil_offset(1)`

## Double and Tween Stencils

You can also set two stencils by applying stencils to different channels ("a" or "b") and using the mode **PULSE_STENCIL.A_TO_B**. An easier way to do this is using:

`set_tween_stencil(animation_curve_a,animation_curve_channel_a,animation_curve_b,animation_curve_channel_b,mode)`

if you use either **PULSE_STENCIL.INTERNAL** or **PULSE_STENCIL.EXTERNAL** you can tween between the shapes by using

`emitter.stencil_tween=.5`

**stencil_tween** should always be a value between 0 and 1.

# 04_ Distributions

## Distributions for U and V

Similarly to how you can assign different distributions in GM's emitters, you can do so with Pulses' emitters.
You have 3 options: **PULSE_RANDOM.RANDOM**(the default), **PULSE_RANDOM.ANIM_CURVE** and **PULSE_RANDOM.EVEN**.

You set U and V coordinates separately with the functions `set_distribution_u` and `set_distribution_v`, like this:

`emitter.set_distribution_u(PULSE_RANDOM.EVEN,10)`

This will distribute particles evenly spaced in 10 rows/columns.

`emitter.set_distribution_u(PULSE_RANDOM.ANIM_CURVE,[anim_curve_asset,"channel_name"])`

This will use an animation channel to distribute the particles.

![Simil Gaussian Distribution](https://i.imgur.com/Ce6bsBi.png)

_This animation curve on the V coordinate would approximate a Gaussian distribution. You can see there would be more particles towards the center (0) than towards the edge (1)_

## Distributions for Life and Speed

Additionally, you can also set distributions for the Life and Speed properties:

`set_distribution_speed(_mode,anim_curve_asset,"channel_name")`

There is no even option for speed or life, only random or animation curve.

## Assigning curves from creation

You can skip these functions and automatically assign curves by making an animation curve asset and adding any or all of the following channels:
* "v_coord"
* "u_coord"
* "speed"
* "life"

These will automatically get assigned to your emitter.

`emitter = new pulse_local_emitter("system_name","particle_name",50,anim_curve_asset)`

_This assigns all the correctly named channels inside anim_curve_asset and gives an outer radius of 50px._


# 05_ Direction Range

Pulse uses the forms to determine the direction a particle will travel. You can deactivate this behaviour by changing:

`emitter.alter_direction = false`

This will use the particle's direction properties instead of Pulse's. The default can also be changed in the script **"Pulse_Default_config"**.

A particle by default will have a direction 0 , or equal to the [normal](https://en.wikipedia.org/wiki/Normal_(geometry)). The normal is a direction perpendicular to the surface. The transversal is the direction going along the surface.
The normal is determined by the form.

It is possible to give a range of min and max directions to the emitter by using:

`emitter.set_direction_range(180)`

In this example, the particles direction is set to be the opposite of the normal, so the particles will travel towards the center of the emitter.
[Example]

`emitter.set_direction_range(85,95)`

In this other example, particles will travel along the form (which is to say, for example, following the direction of a line, instead of coming from it) within a 10 degrees range.
[Example]

# 06_ Focal Points

If you want your particles to travel to or from a point other than the forms center, you can set a focal point:

`emitter.set_focal_point(x,y)`

The focal point coordinates are relative to the emitter.
Focal points are activated immediately when the focal point is different than (0,0).

`emitter.set_focal_point(0,-30)`

`emitter.set_direction_range(180)`

For example, this focal point is set to be at the same x as the emitter, but 30 pixels above it. Because the direction range is opposite to the normal, the particles will travel from wherever they are created towards the focal point.

# 07_ Limit to Edge

You can limit particles to stop at the edge of the form (either outer or inner edge depending on the direction). 
There are different modes you can use:

* **PULSE_TO_EDGE.NONE**:
Particles **won't** stop at the edge of the form.

* **PULSE_TO_EDGE.LIFE**:
This will shorten the particle's life in order for it to not go past the form's edge.

* **PULSE_TO_EDGE.SPEED**:
This will slow the particle's speed in order for it to not go past the form's edge. It won't affect the **acceleration** of the particle, so if the acceleration over life is greater than the speed, particles might still go over the edge.

If you are using a focal point there is the FOCAL variants of these modes, that will ignore the forms edge and instead just use the focal point as reference.

* **PULSE_TO_EDGE.FOCAL_LIFE**:
This will shorten the particle's life in order for it to not go past the focal point.

* **PULSE_TO_EDGE.FOCAL_SPEED**:
This will slow the particle's speed in order for it to not go past the focal point. It won't affect the **acceleration** of the particle, so if the acceleration over life is greater than the speed, particles might still go over the focal point.

This can be set by:

`emitter.force_to_edge = PULSE_TO_EDGE.FOCAL_LIFE`


# 08_ Maps :  Using sprites or surfaces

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

This would take the ALPHA channel of the image and use it to change the size of the particle from 1 to 5.
There is a lot more to say about Maps, so refer to their own manual page for more.


# 09_ Forces

Forces are extra modifiers to your emitters direction. They can be radial, directional, infinite or exist within a limited range. They can also be local or global.
They are created by doing:

`my_force = new pulse_force(x,y,180,PULSE_FORCE.RADIAL)`

`emitter.add_local_force(my_force)`

You can use and modify the same force for different emitters, as its just referenced inside the emitter.
Do consider that any additional force will affect performance.

You can read more about forces in their own manual page.