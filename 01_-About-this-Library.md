# What is ⁂Pulse⁂?

**⁂Pulse⁂** is a **free open source** library made for **GameMaker** . It uses GameMaker's own particle system to make new more complex particle effects.

Particles are (basically) sprites that get moved around the screen given an initial set of values. They are faster to compute than multiple objects and are ideal for things like rain, snow, fire, smoke, splashes, sparks, things that go "boom", "flawmmm" or "splash".

More specifically though, the best use case for particles are situations where its either: 

* Not worth it to animate an fx on its own for it, either because the fx is too small or too big.
* A hand animated (or procgen baked) FX is not responsive enough / the situation that requires the FX is highly dynamic and difficult to predict.

Keep in mind that GameMaker and Pulse's particles are NOT simulations. You can approximate certain effects, but you shouldn't try to simulate water filling a vessel with these particles.

![Particles from a Path](https://i.imgur.com/wMjiaWT.gif)

# ⁂ Why use Pulse instead of GameMaker's particles?

The main difference between GM's vanilla editor and Pulse is the emitters:
While in GM they only determine the position a particle is created, in Pulse they also indicate direction, speed, color, and many other properties!
This allows Pulse to make an "energy charge" effect (you know, when particles accelerate towards a center) with just a few lines of code and zero guesswork from part of the user.
Pulse can also use sprites to determine particle's properties, and use Paths to emit particles. Additionally, Pulse particles, systems and emitters can be exported and imported.

![Particles from a Path](https://i.imgur.com/Mtawmuh.gif)


# ⁂ How to Install

Just download the latest release and `Import Local Package` in your GameMaker project.

## ⁂ Dependencies and Requirements

Latest GameMaker (2024.14) is required.

Dependencies:

* FoxyOfJungle's [TurboGML](https://github.com/FoxyOfJungle/TurboGML)
* [PathPlus](https://github.com/Delfos1/PathPlus)
* [AnimCurve Functions](https://github.com/Delfos1/AnimCurves)
* Pulse is fully compatible with Dragonite's [Macaw](https://dragonite.itch.io/macaw) output (the included function `buffer_from_sprite` is based on this)
* Some functions such as "buffer_from_sprite" and "anim_curves" are my own. They are necessary for Pulse, but I think they are very handy in general, which is why they are not named with pulse at the start.
* [Lookout by Gleb Tsereteli](https://glebtsereteli.itch.io/lookout) (In Demo project only)

# ⁂ Alternatives to Pulse

There are plenty of people doing particle stuff in the GameMaker community. Worth checking them out and comparing with Pulse!

* [GM Party - Particles in 3D space processed by the GPU](https://github.com/Fanatrick/GMParty)
* [sPart by TheSnidr - 3D Particle System](https://marketplace.gamemaker.io/assets/7554/spart-free-3d-particle-system)

# ⁂ Thanks to

FoxyOfJungle, Juju Adams, Red, Grisgram, DragoniteSpam, Gleb Tsereteli, and everyone at the GameMaker Kitchen community.

# ⁂ License

MIT License

Copyright (c) 2025 Matias 'Delfos' Poggini

	Permission is hereby granted, free of charge, to any person obtaining a copy
	of this software and associated documentation files (the "Software"), to deal
	in the Software without restriction, including without limitation the rights
	to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
	copies of the Software, and to permit persons to whom the Software is
	furnished to do so, subject to the following conditions:
	
	The above copyright notice and this permission notice shall be included in all
	copies or substantial portions of the Software.
	
	THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
	IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
	FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
	AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
	LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
	OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
	SOFTWARE.
