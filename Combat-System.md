Draft [Design combat #2](https://github.com/SuperIzzo/BattleDyzx/issues/2)

Battle dyzx uses a physics based combat system (naturally as we model spinning tops combat). We take some liberty interpreting the laws of nature but more or less try to make intuitive sense. Specific formulas and rules may change over time, this document is meant to guide through how the choices behind the numbers and equations are made. Ok, so how does it work?

In a nutshell, the faster you smash into someone the more damage, the heavier you smash into someone the more damage, the faster you spin the more damage, you get the idea. If you haven't already might be a good idea to read [[Dyzk Physics]] first and come back here after.

The goal of the combat mechanics is to provide players with interesting choices how to attack and defend. The most basic action you can perform in the game is to bump your dyzk into another, the nuances of how you perform that bump, i.e. how much you accelerate, what direction you come from, what direction the opponent is going, how long you keep pushing into the other dyzk, etc, lead to different outcomes and provides players with a big toolkit of meaningful choices how to attack and also respond. This is why next we take a look at hitting. 

# Taking a hit

Damage is expressed in two ways - RPM reduction and knockback. And there are two ways to defeat an opponent respectively - stop them from spinning or knock them out of the arena. Every collision is a "hit" and everyone involved take damage. But there are good ways and bad ways to hit.

The mechanics of hitting explained later are dependent on a few quantities:

[[/images/dyzk-hit-vectors.png|Dyzk Hit Vectors|width=300px]]

* Movement direction
* Control direction
* Hit normal (aka direction to impact)
* Dyzk weight ratio
* Speed
* Dyzk balance
* RPM and spin direction (i.e. angular velocity)
* Spikiness (or saw factor)

We'll look at a couple of example scenarios and a few concepts then for more clarity we'll look at knockback and RPM damage separately.
An example (complicated) model implementation can be found [[here|https://github.com/SuperIzzo/TopWar/blob/SP-SimpleNetworking/src/model/DyzkModel.lua]].

## Scenarios

There are a few scenarios that can occur when two dyzx hit. Collision resolution highly depends on the current velocity of the dyzx at the time of the hit. This is not an exhaustive list of all possible hits, but it's meant to guide the design of the mathematics that will resolve more complex cases.

[[/images/dyzk-collisions.png|Dyzk Collision Scenariors]]

|    | Name          | Description                                                                                                           |
|----|---------------|-----------------------------------------------------------------------------------------------------------------------|
| a) | Critical Hit  | White takes sizable RPM damage and is flung away from the impact; black takes minimal RPM damage and no knockback.    |
| b) | Clash         | Minimal knockback for both dyzx; Both dyzx exchange some RPM damage; if both push they start dogfighting*.            |
| c) | Hit v Slash   | White takes some RPM damage and is knocked back; black receives back RPM damage and minimal knockback.                |
| d) | Back Slash    | White receives serious RPM damage, almost no knockback for either dyzk.                                               |
| e) | Slash         | Both dyzx exchange sizable RPM damage, almost no knockback for either dyzk.                                           |

*dogfighting occurs when both dyzx are locked into a grind against each other, when that happens they circle around the collision point and exchange RPM damage repeatedly, until one decides to move away.

## Control Defence

[[/images/dyzk-control-defence.png|Dyzk Control Defence]]

How much damage you take is partially dependant on which way you're controlling the dyzk relative to the hit, simply put pushing directly towards the impact cushions the knockback and the RPM damage. This is only effective within certain angle (forming an arc) and the effectiveness tampers off at the edges of the arc.

## Control Knockback Direction

[[/images/dyzk-control-knockback.png|Dyzk Control Knockback Direction]]

Dyzx pushing control away from the hit can control the direction of the knockback to a certain degree (1/2 of the direction is tacken from the control vector) of course that also means taking higher knockback force.

## Knockback

The rules that govern knockback are as follows:
* Heavier dyzx apply greater knockback
* Heavier dyzx receive less knockback
* Faster moving dyzx apply greater knock
* Dyzx that are pushing control towards the hit receive lower knockback
* Dyzx that are pushing control away from the hit receive higher knockback
* dyzx that are pushing control away from the hit can partially control the direction of the knockback
* Dyzx that are moving towards the hit receive lower knockback
* Dyzx that are moving away from the hit receive higher knockback
* If the two dyzx have the same spin knockback in increased for both
* The knockback is also slightly affected by the combined RPM (faster spinning means more knockback)
* Knockback is affected by the multiplied saw factor (spikier dyzx means more knockback, both need to be spiky)
* Disbalanced dyzx apply more knockback but also receive more knockback
* Knockback depends on the angle between the "attacking" dyzx motion vector and the hit normal
  * hitting head on is a direct strike - it applies most knockback
  * hitting the tangent of a dyzk is a slash - minimal knockack (higher RPM damage)
* Knockback is affected by the spinning of the dyzx (tangential force)
  * The faster the dyzk is spinning the bigger the tangential force in the direction of the spin is
  * If the linear knockback force is small, dyzx with same spin can lock up spinning against each other

## RPM Damage

RPM is determined by the following:
* High saw factor deals more RPM damage
* Dyzx with lower saw receive less RPM damage
* Heavier dyzx deal more RPM damage
* Faster moving dyzx apply more damage
* Damage depends on the angle between the attacking dyzx motion vector and the hit normal
  * hitting head on applies less RPM damage
  * hitting the tangent of a dyzk is a slash - much higher RPM damage

In addition RPM is lost over time at a constant rate. Disbalanced dyzx lose RPM faster (due to precession).