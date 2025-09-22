Handler functions are the functions used to search, fetch, import, export or delete any of Pulse's components.

# Function list

## Store/Fetch

### pulse_store_particle
`pulse_store_particle(_particle,[_override] )`

> **Returns:** Stored Pulse Struct

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _particle | Pulse Particle | The Particle to be stored. |
| _override | Bool | Whether to override the component if one with the same name already exists. Default: False |

Stores a Pulse Particle in the global struct. Doing this is the recommended workflow for Pulse, and its necessary for importing cache.

### pulse_fetch_particle
`pulse_fetch_particle(_particle,[_override] )`

> **Returns:** Stored Pulse Struct / Undefined

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _name | String | The Particle's name to be fetched. |

Returns the stored component by name, or undefined if it doesn't exist.

### pulse_store_system
`pulse_store_system(system,[_override] )`

> **Returns:** Stored Pulse Struct

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| system| Pulse System | The System to be stored. |
| _override | Bool | Whether to override the component if one with the same name already exists. Default: False |

Stores a Pulse System in the global struct. Doing this is the recommended workflow for Pulse, and its necessary for importing cache.

### pulse_fetch_system
`pulse_fetch_system(_name )`

> **Returns:** Stored Pulse Struct / Undefined

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _name | String | The System's name to be fetched. |

Returns the stored component by name, or undefined if it doesn't exist.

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

### pulse_fetch_emitter
`pulse_fetch_emitter(_name )`

> **Returns:** Stored Pulse Struct / Undefined

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _name | String | The Emitter's name to be fetched. |

Returns the stored component by name, or undefined if it doesn't exist.


## Component Exists

### pulse_exists_particle
`pulse_exists_particle(_name )`

> **Returns:** 1 = Exists in storage , 0 = Not found in storage ,-1 = Not a Pulse component, 2 = Non-stored component 

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _name | String or Struct | The string name or a variable containing a Particle struct |

Checks if a particle exists in the storage with the name provided as string or if its a Particle component.

### pulse_exists_system
`pulse_exists_system(_name )`

> **Returns:** 1 = Exists in storage , 0 = Not found in storage ,-1 = Not a Pulse component, 2 = Non-stored component 

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _name | String or Struct | The string name or a variable containing a System struct |

Checks if a system exists in the storage with the name provided as string or if its a System component.

### pulse_exists_emitter
`pulse_exists_emitter(_name )`

> **Returns:** 1 = Exists in storage , 0 = Not found in storage ,-1 = Not a Pulse component, 2 = Non-stored component 

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _name | String or Struct | The string name or a variable containing a Emitter struct |

Checks if a emitter exists in the storage with the name provided as string or if its a Emitter component.