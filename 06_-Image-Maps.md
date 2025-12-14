# Creating and Using Image Maps

1. Generate a buffer from a sprite using `buffer_from_sprite(_sprite,_subimage)` or `buffer_from_surface(_surface)` functions in the Draw event of an instance in this way:

`image_map = buffer_from_sprite(spr_name,0)`

You can also use the results of Dragonite's [Macaw](https://dragonite.itch.io/macaw), which generates a random Fractal Noise texture, as an input.

2. Add the buffered sprite as a map to an Emitter using [.set_diplacement_map(image_map)](https://github.com/Delfos1/Pulse/wiki/03A_-Emitters-%E2%80%90-Function-list#set_diplacement_map) or [.set_color_map(image_map)](https://github.com/Delfos1/Pulse/wiki/03A_-Emitters-%E2%80%90-Function-list#set_color_map). Each Emitter can store one Displacement Map and one Color Map.

3. Apply the displacement or color map to a [distribution](https://github.com/Delfos1/Pulse/wiki/03A_-Emitters-%E2%80%90-Function-list#distributions). Displacement Maps use the color information of the image to alter the following properties of a particles: position, size, speed, orientation, life and  color. Color Maps affect the color of each individual particle to recreate the image.

# Functions

Once you have a map loaded in, you can modify the way it is used by Pulse without changing the buffer. You can do so with the following functions:
These can be modified at runtime with no overhead, and can be very useful for generating moving effects or providing alternate versions of the effect without loading another image.

### .set_uv_scale
`.set_uv_scale(u,v)`
| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
|      u        |   Real        | Scale on the U axis. A positive number where 1 = 100% |
|      v        |   Real        | Scale on the V axis. A positive number where 1 = 100% |

Scales the map on either coordinate.

### .set_offset
`.set_offset(x,y)`
| Argument      | Datatype      | Purpose       |
| ------------- | ------------- |:-------------:|
|     x         |  Real         |  Offset of the x axis. A number between 0 and 1  |
|      y        |  Real         |  Offset of the x axis. A number between 0 and 1  |

Offsets the displacement map. The displacement map wraps around.


