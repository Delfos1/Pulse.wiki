# Overview

Pulse allows saving the results of any `.pulse()` from en emitter into a `Pulse Cache`. Think of a `Pulse Cache` as a simplified Emitter, which can only emit already generated particles. 
This has a great impact on performance, especially on emitters that make heavy use of displacement maps, color maps, or other distribution modifiers.
Ideally, any recurring effect that doesn't have dynamic elements should be emitted through a Cache.

When generating particles for a cache, keep in mind the life of the particles, the amount emitted at any point, as well as if it's going to be emitted continuously or just bursted. Considering these factors will help you decide how many generated particles you want stored in a cache, so the result always feels like a unique emission.

Caches can also react to collisions, which can help break down the feeling of repeatedness. On the other hand, consider that when saving the generated particles, if there is a collision active, the particles will be saved as if they are colliding when emitted from a cache.

When emitting particles, the cache will emit them in the order they were added. By default, the cache array will be shuffled when reaching the end, as to have a different effect every time. However if you would like to keep the cache in order (for example, if each pulse is intended as a single, crafted effect) this can be deactivated.

# Constructor

### pulse_cache **constructor**
```gml
new pulse_cache(_emitter , [_cache])
``` 
| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _emitter | Pulse Emitter |  The emitter from which the particles will be emitted. This is used to update collisions and to get the main particle type.   | 
| [_cache]| Array | An array populated by a Pulse emitter's output. By default it is empty. Particles can be added with the add_particles() methods    | 

Creates a Pulse Cache storage. Cache can't be stored.

# Function List

## Setters

### .add_particles
`.sadd_particles(array)`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| array | Array| array with the results of a pulse emit.  | 

Adds particles to the cache. Whenever particles are added, the internal `part_type` is updated to the latest particle. A cache can only emit with one particle and one system

***

### .set_particle_type
`.set_particle_type(_particle)`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _particle| String or Pulse Particle | A pulse Particle, or the name as a string if the particle has been stored. By default it creates a new particle with the default name.  | 

Manually alters the particle type

***

### .set_system
`.set_system(_system)`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _system| String or Pulse System |  A pulse System, or the name as a string if the system has been stored. By default it creates a new system with the default name.  | 

Manually alters the system.

***

### .set_default_amount
`.set_default_amount(_amount_request)`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _amount_request| Real |  The default amount of particles requested on each pulse.  | 

Sets the default amount of particles requested on each pulse.

***

### .set_shuffle
`.set_shuffle(_bool)`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _bool| Bool |  ther or not the shuffling of the cache is active.  | 

If active, shuffling will mix the particles' order in the array after emitting them all.

***
## Essential Methods

### .destroy
`.destroy()`

Destroys all contents of the emitter struct.

***

### .pulse
`.pulse([_amount_request],[x],[y])`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _amount_request| Real |  The amount of particles requested on each pulse. By default it uses the `default_amount`  | 
| x | Real |  X coordinate, relative to the system. Default : 0 | 
| y | Real |  Y coordinate, relative to the system. Default : 0 | 

Emits the particles in a single burst. The amount of particles may be pre-processed by the system if there is a [limit](https://github.com/Delfos1/Pulse/wiki/04_-Systems-%E2%80%90--Function-List#set_particle_limit) in place.

***
## Collisions

### .add_collisions
`.add_collisions(_object)`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:----------------:|
| _object       | Multiple      | Can be an object, instance, tile or any valid ID that can be used in GM's collision functions  |

Adds a collision element to be checked by the collision function.

***

### .remove_collisions
`.remove_collisions(_object)`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:----------------:|
| _object       | IDs           | Can be an object, instance, tile or any valid ID that can be used in GM's collision functions  |

Removes a collision element that was added previously

***

### .check_collisions
`.check_collisions(x,y,_collision_obj=collisions, _occlude = true, _prec = false , _rays = 32 )`
| Argument      | Datatype      | Description      |
| ------------- | ------------- |:----------------:|
| x             | Real          | X room coordinate to use to check for the collision.   |
| y             | Real          | Y room coordinate to use to check for the collision.  |
| [_collision_obj]   | IDs      | Objects to check for the collision. Any collideable element that can regularly be an argument for collision functions, or can be left blank to use the internal emitter list.  |
| [_occlude ]   | Bool          | Whether the collision will affect the emitter (true) or not (false). DEFAULT: True  |
| [_prec ]      | Bool          | Whether the collision is precise (true, slow) or not (false, fast). DEFAULT: False |
| [_rays ]      | Real          | Amount of rays emitted to create a stencil collision. More rays make for a more precise emitter shape. . DEFAULT: 32 |

Checks for collisions with the emitter and can generate a modified stencil which adapts to colliding objects. Returns an array that contains the IDs of all colliding instances .

***
