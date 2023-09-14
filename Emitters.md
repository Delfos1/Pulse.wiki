# What are Emitters

Emitters in Pulse are different than what emitters are in native GM. In native GM, emitter is just the shape from which particles will spawn. In Pulse, emitters contain all sorts of tools to position, direct, orient and even color your particles. This is the core of Pulse and where the interesting stuff happens and, because of that, it has a lot of moving parts.

# The Basics
## How to create emitters

Emitters are created within any object (as of time of writing, they are not stored in the global.pulse space, but they might in the future)
To make them, do:

`emitter = pulse_local_emitter("system_name","particle_name")`

Notice that arguments for the system and particle are optional. If you don't provide them (or you provide a name that doesn't exist), Pulse will create new ones for you and you'll get a warning message on your Output window.

## How to change emitters

Without going into details, you can chain property setters just as you did with Particles, with fluent syntax:

`emitter.set_radius(0,50).set_transform(1,2,180)`

## How to delete emitters

Emitters (so far) only exist referenced inside an instance. Simply removing that instance or the variable referencing the struct will set the emitter on its way to the great beyond. But if you want it to go there _faster_ you can simply mark it for deletion like this:

` delete emitter`

as explained in the [GameMaker Manual](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Structs.htm).

## How to emit from emitters

That's the most important question, isn't it?

`emitter.pulse(100,x,y)`

This will create 100 particles, taking [x,y] as the central coordinate for whatever form the emitter has.

Those are the basic concepts, in the next section I will explain Pulse emitters in more depth. If you want to understand why would you choose Pulse over vanilla GM, keep reading!

# In-depth look at emitters

## 01_ Form : the coordinate space where particles are spawned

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

2. **Line**

The line form requires establishing a second point, relative to the point of emission. It can also have a radius, which effectively makes this form work as a rectangle of any proportion and angle. You can use a negative inner radius for different effects.
You can set it with

`emitter.form_line(x,y)`


3. **Path**

The path form uses a path asset created in GameMaker, either in the IDE or dynamically in code. Again, radius works as the thickness of the line.
You can set it with

`emitter.form_path(path asset)`

A path can be either in the room, generated at runtime or as an asset.
In the future, you will be able to use the _speed_ property of the curve to alter the particle in any way you want.



