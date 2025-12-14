To start using Pulse you will need to create one of each three fundamental components:

* Particle
* System
* Emitter

You can click on each to see a more in-depth description, but essentially:
Particles are the units, Systems are the containers, and Emitters are the generators. Particles and systems can be created independently, but Emitters **require** a particle and a system.

# Creating Particles, Systems, Emitters
```gml

particle = new pulse_particle("particle_name");
system = new pulse_system("system_name");

emitter = new pulse_emitter(system,particle );

```

Doing this will create an emitter and it will link to a particle and a system that only exist **locally**. While this is possible to do, it is not desirable.
Particles and Systems are intended to be stored in Pulse's global storage. By storing them and giving them a name they can be used, fetched, cloned and destroyed project wide with Pulse's functions.
Emitters on the other hand don't need to be stored unless they are meant to be used as a template for other emitters.

```gml

var particle = new pulse_particle("particle_name");
var system = new pulse_system("system_name");

pulse_store_particle(particle )
pulse_store_system(system )

/// And in a different object
emitter = new pulse_emitter("system_name","particle_name" );
```

Working this way, particles and systems can be referenced anywhere by several emitters at the same time. Notice that the local versions of the particle and emitter need to be destroyed.

# Assigning Properties

By assigning properties is how we design our effect. Pulse provides all of GameMaker's setter functions (some of them compressed for convenience) and offers a few more functions that make it easier to predict the final look of a particle:

```gml

particle = new pulse_particle("spark_01");

particle.set_sprite(spr_spark,true,false).set_size(.2,.5).set_final_size(1.5)

pulse_store_particle(particle)
```

This will create a particle called `"spark_01"`, assign an animated sprite called `spr_spark`, a starting size between `.2` and `.5` and an average final size of `1.5`. Notice that the particle is stored *after* setting the properties.


```gml

particle = pulse_store_particle( new pulse_particle("spark_01"));

particle.set_sprite(spr_spark,true,false).set_size(.2,.5).set_final_size(1.5)
```
Doing this is also valid, although it might make it more difficult (or impossible) for Feather to show any autocomplete options.

Apply settings to the system and the emitter as you see fit, and then emit your particles by calling the `.pulse()` method. 

Congratulations! You are using Pulse.

Check out the function lists to see the possibilities that lie ahead in more detail.

**Have fun!**

