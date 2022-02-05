Draft [Design combat #2](https://github.com/SuperIzzo/BattleDyzx/issues/2)

Battle dyzx uses a physics based combat system (naturally as we model spinning tops combat). We take some liberty interpreting the laws of nature but more or less follow intuition. So how does it work?

In a nutshell, the faster you smash into someone the more damage, the heavier you smash into someone the more damage, the faster you spin the more damage, you get the idea. If you haven't already might be a good idea to read [[Dyzk Physics]] first and come back here after.

# Taking a hit

Damage is expressed in two ways - RPM reduction and knockback. And there are two ways to defeat an opponent respectively - stop them from spinning or knock them out of the arena. Every collision is a "hit" and everyone involved take damage. But there are good ways and bad ways to hit.

The mechanics of hitting are dependent on a few quantities:

* Movement direction
* Control direction
* Hit normal
* Dyzk weight ratio
* Speed
* Dyzk balance
* RPM and spin direction (i.e. angular velocity)
* Spikiness (or saw factor)

[[/images/dyzk-hit-vectors.png|Dyzk Hit Vectors|width=300px]]

For simplicity we'll look at knockback and RPM damage separately, even though they result from the same quantities.

## Knockback

The rules that govern knockback are as follows:
* Heavier dyzx apply greater knockback
* Faster moving dyzx apply greater knock
* Dyzx that are pushing control towards the hit receive lower knockback
* Dyzx that are pushing control away from the hit receive higher knockback
* Dyzx that are moving towards the hit receive lower knockback
* Dyzx that are moving away from the hit receive higher knockback
* If the two dyzx have the same spin knockback in increased for both
* The knockback is also slightly affected by the combined RPM (faster spinning means more knockback)
* Knockback is affected by the multiplied saw factor (spikier dyzx means more knockback, both need to be spiky)
* Disbalanced dyzx apply more knockback but also receive more knockback
* Knockback depends on the angle between the "attacking" dyzx motion vector and the hit normal
  * hitting head on is a direct strike - it applies most knockback
  * hitting the tangent of a dyzk is a slash - minimal knockack (higher RPM damage)



An example (complicated) model can be found [[here|https://github.com/SuperIzzo/TopWar/blob/SP-SimpleNetworking/src/model/DyzkModel.lua]].