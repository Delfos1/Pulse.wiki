# What is Pulse? Why and when to use it? 

**Pulse** is a **free** library made for **GameMaker 2023.8** . It uses GameMaker's own particle system to make new more complex particle effects.
Particles are (basically) sprites that get moved around the screen given an initial set of values. They are faster to compute than multiple objects and are ideal for things like rain, snow, fire, smoke, splashes, sparks, things that go "boom", "fuamm" "splasm!" and "triririri".
More specifically though, the best use case for particles are situations where its either: 
* Not worth it to animate an fx on its own for it, either because the fx is too small or too big.
* A hand animated (or procgen baked) FX is not responsive enough / the situation that requires the FX is highly dynamic and difficult to predict.

Another thing to keep in mind is that particles (GMs and Pulse's in particular) are NOT simulations. You can approximate certain effects, but you shouldn't try to simulate water filling a vessel with these particles.

![Different particle effects](https://i.imgur.com/idPpHxO.gif)

The main difference between GM's vanilla editor and Pulse is the emitters:
While in GM they only determine the position a particle is created, in Pulse they also indicate direction, speed, color, and many other properties!
This allows Pulse to make an "energy charge" effect (you know, when particles accelerate towards a center) with just a few lines of code and zero guesswork from part of the user.
Pulse can also use sprites to determine particle's properties, and use Paths to emit particles!

![Fire Effect](https://i.imgur.com/AzWEh2l.gif)

![Particles from a Path](https://i.imgur.com/Mtawmuh.gif)

# How to Install

Just download the latest release and `Import Local Package` in your GameMaker project.

## Dependencies and Others

A couple of functions are copied over from FoxyOfJungle's TurboGML . Be sure to delete the TurboGML_Extract from the Pulse folder if you are using it (which I recommend you do!)

If you want to use generated noise maps for your particles, I recommend Dragonite's Macaw. I used it as a base for my own buffer_from_sprite format, so Pulse is natively compatible to Macaw's returned type.

The scripts "buffer_from_sprite" and "anim_curves" are my own. They are necessary for Pulse, but I think they are very handy in general, which is why they are not named with pulse at the start.

# Alternatives to Pulse

There are plenty of people doing particle stuff in the GameMaker community. Worth checking them out and comparing with Pulse!

* [GM Party - Particles in 3D space processed by the GPU](https://github.com/Fanatrick/GMParty)
* [Burrn by Foxy - Particle system that uses IDE particles](https://github.com/FoxyOfJungle/Burrn)