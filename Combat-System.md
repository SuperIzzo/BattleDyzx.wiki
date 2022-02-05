Battle dyzx uses a physics based combat system (naturally as we model spinning tops combat). We take some liberty interpreting the laws of nature but more or less follow intuition. So how does it work?

In a nutshell, the faster you smash into someone the more damage, the heavier you smash into someone the more damage, the faster you spin the more damage, you get the idea. If you haven't already might be a good idea to read [[Dyzk Physics]] first and come back here after.

Damage is expressed in two ways - RPM reduction and knockback. And there are two ways to defeat an opponent respectively - stop them from spinning or knock them out of the arena.

Every collision is a "hit" and everyone involved take damage. But there are good ways and bad ways to hit. The mechanics of hitting are dependent on a few quantities:

[[/images/dyzk-hit-vectors.png|Dyzk Hit Vectors|width=300px]]

* Movement direction
* Control direction
* Hit normal
* Dyzk weight ratio
* Speed
* Dyzk balance
* RPM and spin direction (i.e. angular velocity)
* Spikiness (or saw factor)

An example (complicated) model can be found [[https://github.com/SuperIzzo/TopWar/blob/SP-SimpleNetworking/src/model/DyzkModel.lua|here]].