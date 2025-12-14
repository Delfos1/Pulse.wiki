# What are Emitters

Emitters in Pulse are different than what emitters are in native GM. In native GM, an emitter is just the area from which particles will spawn. In Pulse, emitters contain all sorts of tools to position, direct, orient and even color your particles. This is the core of Pulse and where the interesting stuff happens and, because of that, it has a lot of moving parts.

# The Basics
## How to create emitters

Emitters are created via the `new` operator:

```gml
emitter = new pulse_emitter("system_name","particle_name")
```

Notice that arguments for the system and particle are optional. If you don't provide them (or you provide a name that doesn't exist), Pulse will create new ones for you and you'll get a warning message on your Output window.
The emitter created can be modified and used as such without storing it. Storing an emitter is useful if you wish to create a base emitter from which new emitters will be derived. 
For example, you could create a base emitter for all explosions in the game, then clone the stored emitter into local instances and modify it depending on the size and type of the explosion:

```gml
explosion_emitter = new pulse_emitter("system_name","part_smoke");
pulse_store_emitter(explosion_emitter,"my_explosion",false);

// On another object we can retrieve a copy of that emitter:
clone = pulse_clone_emitter("my_explosion");
```

## How to change emitters

You can chain property setters just as you did with Particles, with fluent syntax:
```gml
emitter.set_radius(0,50).set_u_mask(0.1,0.9)
```

## How to delete emitters

Emitters need to be destroyed by calling their `.destroy()` method, otherwise there is risk of a memory leak.
You can destroy them in a few ways:

```gml
emitter.destroy()
//or
pulse_destroy_emitter(emitter)
// or 
pulse_destroy_emitter("stored_emitter_name")

```

## How to emit from emitters

That's the most important question, isn't it?

`emitter.pulse(100,x,y)`

This will create 100 particles, taking [x,y] as the central coordinate for whatever form the emitter has.

Those are the basic concepts, in the next section I will explain Pulse emitters in more depth. If you want to understand why would you choose Pulse over vanilla GM, keep reading!