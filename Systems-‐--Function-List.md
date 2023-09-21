# Function list

These are the functions contained within any singular System struct. They are used to set different kind of properties. You use them like this:

`system_local_var.set_update(false).set_draw(false)`

or

`global.pulse.part_system.system_name.set_update(false).set_draw(false)`

or

`emitter.part_system.set_update(false).set_draw(false)`

# Important Variables

## wake_on_emit
> boolean

## sleep_when_empty
> boolean

## threshold
> integer

***
# Property Setters

## set_depth
> (_depth)
## set_update
> (_bool)
## set_draw
> (_bool)
## set_layer(_layer)
## set_draw_oldtonew(_bool)
## set_position(_x,_y)
## set_super_sampling(_active, _samples)
## reset()

***

## update_system(_resample=1)
## draw_it()
## make_asleep()
## make_awake()

