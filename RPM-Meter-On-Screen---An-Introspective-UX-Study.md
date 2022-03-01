This is a bit of a quick and dirty UX study on RPM meter ideas in battle dyzx, because I caught a problem when I tested the first implementation I tried and realized I need to step back and consider a few things.

# Is RPM useful to see?

First things first, is RPM something that even needs to be displayed to players.
One of the ways to achieve victory is to reduce everyone else's RPM to 0 while retaining yours, it is a very useful information represented visually, however there is one other way this is conveyed to players - RPM is literally the speed with at which dyzx rotate, so in a way that is already visible without adding additional UI elements, the caveat being you can only tell the relative RPM when dyzx are spinning slow enough (which is 10-15% left of their lifetime). As a player I would rather have RPM displayed in an easy to read format, because it helps me make tactical decisions about whether to engage in combat, who to target next and what means of elimination to go for. So with that in mind RPM needs to be displayed.

# RPM display form

Internally the metric is two numbers - one is the current angular velocity, which can be positive or nagative depending on spin direction, the other is a max angular velocity which is a soft limit (may be able to go over); it is the initial angular velocity. Different dyzx have a different maximum.

The obvious choice for representing this is a gauge (e.g. health bar, speedometer, etc...) - it's familiar form, easy to read/scan. So on surface level - yes it needs to be that so as a mental shortcut I concluded there, but there are some other questions which need to be asked:

* should it display numbers?
* should it display damage?
* should it display direction?
* should it display a scale?
* should it be a bar an arc a circle?
* what else could it display?