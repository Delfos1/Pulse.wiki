Handler functions are the functions used to search, fetch, import, export or delete any of Pulse's components.

# Function list

### pulse_convert_particles
`pulse_convert_particles(part_system)`

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| part_system| Asset.GMParticleSystem | The particle system asset you wish to convert. |

Convert particle assets made with the Particle Editor into Pulse Particles. The emitter configuration is not copied. Particles are named after the emitter they belong to and automatically stored.

***

## Component Exists

### pulse_exists_particle
`pulse_exists_particle(_name )`

> **Returns:** 1 = Exists in storage , 0 = Not found in storage ,-1 = Not a Pulse component, 2 = Non-stored component 

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _name | String or Struct | The string name or a variable containing a Particle struct |

Checks if a particle exists in the storage with the name provided as string or if its a Particle component.

***

### pulse_exists_system
`pulse_exists_system(_name )`

> **Returns:** 1 = Exists in storage , 0 = Not found in storage ,-1 = Not a Pulse component, 2 = Non-stored component 

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _name | String or Struct | The string name or a variable containing a System struct |

Checks if a system exists in the storage with the name provided as string or if its a System component.

***

### pulse_exists_emitter
`pulse_exists_emitter(_name )`

> **Returns:** 1 = Exists in storage , 0 = Not found in storage ,-1 = Not a Pulse component, 2 = Non-stored component 

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _name | String or Struct | The string name or a variable containing a Emitter struct |

Checks if a emitter exists in the storage with the name provided as string or if its a Emitter component.

***

## Clone

### pulse_clone_particle
`pulse_clone_particle(_particle,[__new_name] )`

> **Returns:** Stored Pulse Struct

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _particle | Pulse Particle or String | The Particle to be cloned or the name of the particle. |
| __new_name| String | Name for the particle clone. Default: undefined (same as origin particle, plus "_copy")|

Duplicates a particle and stores it. Returns the new particle.

***

### pulse_clone_system
`pulse_clone_system(_system,[__new_name] )`

> **Returns:** Stored Pulse Struct

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _system | Pulse System or String | The system to be cloned or the name of the system. |
| __new_name| String | Name for the system clone. Default: undefined (same as origin system, plus "_copy")|

Duplicates a system and stores it. Returns the new system.

***

### pulse_clone_emitter
`pulse_clone_emitter(_emitter)`

> **Returns:** Local Pulse Emitter

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _emitter| Pulse Emitter or String | The emitter to be cloned or the name of the emitter. |

Duplicates an emitter and returns it. It is not stored by default.

***

## Destroy

### pulse_destroy_particle
`pulse_destroy_particle(_name )`

> **Returns:** Bool

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _name | String or Struct | The string name or a variable containing a Particle struct |

Destroys a particle both from the GameMaker index as from Pulse's storage. Returns true if it was destroyed or false if not.

***

### pulse_destroy_system
`pulse_destroy_system(_name )`

> **Returns:** Bool

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _name | String or Struct | The string name or a variable containing a system struct |

Destroys a system both from the GameMaker index as from Pulse's storage. Returns true if it was destroyed or false if not.

***

### pulse_destroy_emitter
`pulse_destroy_emitter(_name )`

> **Returns:** Bool

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _name | String or Struct | The string name or a variable containing an emitter struct |

Destroys an emitter both from the GameMaker index as from Pulse's storage. Returns true if it was destroyed or false if not.

***

### pulse_destroy_all
`pulse_destroy_all()`

 Destroys all stored particle types, particle systems, and emitters.

***

## Store/Fetch

### pulse_store_particle
`pulse_store_particle(_particle,[_override] )`

> **Returns:** Stored Pulse Struct

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _particle | Pulse Particle | The Particle to be stored. |
| _override | Bool | Whether to override the component if one with the same name already exists. Default: False |

Stores a Pulse Particle in the global struct. Doing this is the recommended workflow for Pulse, and its necessary for importing cache.

***

### pulse_fetch_particle
`pulse_fetch_particle(_particle,[_override] )`

> **Returns:** Stored Pulse Struct / Undefined

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _name | String | The Particle's name to be fetched. |

Returns the stored component by name, or undefined if it doesn't exist.

***

### pulse_store_system
`pulse_store_system(system,[_override] )`

> **Returns:** Stored Pulse Struct

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| system| Pulse System | The System to be stored. |
| _override | Bool | Whether to override the component if one with the same name already exists. Default: False |

Stores a Pulse System in the global struct. Doing this is the recommended workflow for Pulse, and its necessary for importing cache.

***

### pulse_fetch_system
`pulse_fetch_system(_name )`

> **Returns:** Stored Pulse Struct / Undefined

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _name | String | The System's name to be fetched. |

Returns the stored component by name, or undefined if it doesn't exist.

***

### pulse_store_emitter
`pulse_store_emitter(_emitter,_name,[_override] )`

> **Returns:** Stored Pulse Struct

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _emitter | Pulse Emitter | The Emitter to be stored. |
| _name | String | The name to assign to the emitter. |
| _override | Bool | Whether to override the component if one with the same name already exists. Default: False |

Stores a Pulse Emitter in the global struct.
Emitters are not required to be stored globally. This is recommended if you wish to have a "parent" emitter, from which to make local copies of. For example, an "explosion" emitter could be stored as a parent, and the local copies could be altered to different sizes to match the source of the explosion.

***

### pulse_fetch_emitter
`pulse_fetch_emitter(_name )`

> **Returns:** Stored Pulse Struct / Undefined

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _name | String | The Emitter's name to be fetched. |

Returns the stored component by name, or undefined if it doesn't exist.

***

## Exporting

### pulse_export_particle
`pulse_export_particle(_particle, [file])`

> **Returns:** File path as a string.

| Argument      | Datatype       | Purpose       |
| ------------- | -------------  |:-------------:|
| _particle     | Pulse Particle | The particle you wish to export. |
| file          | String         | The directory and file name to save the particle. If left undefined or the directory is not found, it will open a save dialogue. |

Exports a particle as a `.pulsep` file.

***

### pulse_export_system
`pulse_export_system(_system, [file])`

> **Returns:** File path as a string.

| Argument      | Datatype       | Purpose       |
| ------------- | -------------  |:-------------:|
| _system     | Pulse System | The system you wish to export. |
| file          | String         | The directory and file name to save the system. If left undefined or the directory is not found, it will open a save dialogue. |

Exports a system as a `.pulses` file.

***

### pulse_export_emitter
`pulse_export_emitter(_emitter,[_export_particle],[_export_system],[_export_path],[file])`

> **Returns:** File path as a string.

| Argument      | Datatype       | Purpose       |
| ------------- | -------------  |:-------------:|
| _emitter      | Pulse System   | The emitter you wish to export. |
| [_export_particle]| Bool       | Whether to export the particle together with the emitter |
| [_export_system]  | Bool       | Whether to export the system together with the emitter |
| [_export_path]    | Bool       | Whether to export the path together with the emitter |
| [file] |  String | The directory and file name to save the system. If left undefined or the directory is not found, it will open a save dialogue. |

Exports an emitter as a `.pulsee` file. It has the option to also export the particle, system and path together with the emitter.

***

### pulse_export_cache
`pulse_export_cache(_cache,[_export_particle],[_export_system],[_export_path],[file])`

> **Returns:** File path as a string.

| Argument      | Datatype       | Purpose       |
| ------------- | -------------  |:-------------:|
| _cache        | Pulse Cache   | The cache you wish to export. |
| [_export_particle]| Bool       | Whether to export the particle together with the cache|
| [_export_system]  | Bool       | Whether to export the system together with the cache|
| [_export_path]    | Bool       | Whether to export the path together with the cache|
| [file] |  String | The directory and file name to save the system. If left undefined or the directory is not found, it will open a save dialogue. |

Exports the cache as a `.pulsep` file. It has the option to also export the particle, system and path together with the cache.

***

## Importing

### pulse_import_particle
`pulse_import_particle(_particle, [file])`

> **Returns:** Reference to the stored particle.

| Argument      | Datatype       | Purpose       |
| ------------- | -------------  |:-------------:|
| _particle_file| String         | The directory and file name of the saved particle. |
| _overwrite    | Bool | Whether to overwrite a particle of the same name if it already exists (true) or not (false). DEFAULT: False |


Imports a particle saved as a .pulsep file in the safe directory and stores it. Returns a reference to the global storage.

***

### pulse_import_system
`pulse_import_system(_system, [file])`

> **Returns:** Reference to the stored system.

| Argument      | Datatype       | Purpose       |
| ------------- | -------------  |:-------------:|
| _system_file| String         | The directory and file name of the saved system. |
| _overwrite    | Bool | Whether to overwrite a system of the same name if it already exists (true) or not (false). DEFAULT: False |


Imports a system saved as a `.pulses` file in the safe directory and stores it. Returns a reference to the global storage.

***

### pulse_import_emitter
`pulse_import_emitter(_emitter_file)`

> **Returns:** Reference to a new, not-stored emitter.

| Argument      | Datatype       | Purpose       |
| ------------- | -------------  |:-------------:|
| _emitter_file| String         | The directory and file name of the saved emitter. |


Imports an emitter saved as a `.pulsee` file in the safe directory. Unlike particles and systems, emitters are not stored by default. This is because its more likely that the user will want to create a local copy of an emitter, with the stored emitter as a template.

***
### pulse_import_cache
`pulse_import_cache(_cache_file)`

> **Returns:** New cache

| Argument      | Datatype       | Purpose       |
| ------------- | -------------  |:-------------:|
| _cache_file   | String         | The directory and file name of the saved cache. |

Imports a cache saved as a `.pulsec` file in the safe directory and stores it. Returns a new cache.
