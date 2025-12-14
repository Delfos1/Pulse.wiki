# What are Particles

**Particles** are the main component of any particles system, and contain many of the visual and behavior elements. In the native GameMaker particle systems, particles are also responsible for direction, speed, life, etc, and can't receive any input from either the emitter or the game at large. In Pulse, most of these properties can be handled by the emitter instead.

 Every instance of a particle will refer to its parent, called the `particle type`in GameMaker. While some of the properties are sampled at the moment of generation (at `launch`) others are referenced throughout the life of the particle, and therefore changing these properties will alter *all* particles, simultaneously (`live`).

Pulse can use the same data to emit GameMaker Particles and Instances (called `Instance Particles` in Pulse).

# Creating Particles in Pulse

The best way to create a particle is using the `new` operator with the Particle `constructor`, and then storing it.

```gml
// Create the particle
my_particle = new pulse_particle("particle_name");

/* ... 
configure the particle
... */

//Store it for universal use
pulse_store_particle(my_particle, false);

```

Alternatively, particles can be created while creating an emitter:

```gml
// name it using any string
emitter = new pulse_emitter("system","particle");
// or create a particle using the default name by leaving the argument empty:
emitter_2 = new pulse_emitter("system",);
```
Neither of these particles will be stored by default and should be memory managed accordingly. They also can't be assigned by referencing their names.

# Destroying Particles

Particles need to be destroyed manually. Although they are the most lightweight part of a particle system, they will occupy memory. You can destroy them in a few ways:

```gml
my_particle.destroy()

//or use the following methods to also remove them from storage:
pulse_destroy_particle(my_particle)
// or 
pulse_destroy_my_particle("my_particle_name")
 ```