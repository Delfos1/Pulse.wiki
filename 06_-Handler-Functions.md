Handler functions are the functions used to search, fetch, import, export or delete any of Pulse's components.

# Function list

## Store/Fetch

### pulse_store_particle
`pulse_store_particle(_particle,[_override] )`

> **Returns:** 1 = Exists in storage , 0 = Not found in storage ,-1 = Not a Pulse component, 2 = Non-stored component 

| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
| _particle | String or Struct | The string name or a variable containing a System struct |
| _override | String or Struct | The string name or a variable containing a System struct |



## "Exists" checkers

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