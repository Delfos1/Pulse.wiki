# What are Systems

Systems are the "containers" or handlers of the particles. Particles exist within the coordinate space of a system, and are updated and drawn by them at a certain depth or layer. This coordinate space can be rotated, positioned and colored, although it is important to notice that not all of Pulse functionality will work with a system not placed in 0x0y with an angle of 0 (mainly collisions and forces will be affected by this).

**GameMaker** refers as 'systems' to the particle system asset, which contains emitters and particle type definitions. In Pulse, each component is defined on its own, and only referenced in the _Emitter_, instead of the _system_.

# Creating Systems in Pulse

The best way to create a system is using the `new` operator with the System `constructor`, and then storing it.

```gml
// Create the system
my_system = new pulse_system("system_name");

/* ... 
configure the system
... */

//Store it for universal use
pulse_store_system(my_system, false);

```

Alternatively, systems be created while creating an emitter:

```gml
// name it using any string
emitter = new pulse_emitter("system","particle");
// or create a system using the default name by leaving the argument empty:
emitter_2 = new pulse_emitter( ,"particle");
```
Neither of these systems will be stored by default and should be memory managed accordingly.


  