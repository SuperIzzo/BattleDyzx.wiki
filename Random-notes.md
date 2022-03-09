# Design

Player colors - red, blue, green, yellow

Direction arrow - every action should have immediate feedback, if moving is slow, there should be visual indication

Early feedback was that there's not much to do out of combat / (there was no reason to engage in combat either). Another problem I had in previous version was abilities had individual cooldowns which made it difficult to track, one possible solution to both of these issues is have the player gain energy by doing something (e.g. collect stuff)

# Design Pilars

* Player expression through gameplay creativity - players should be able to customise aspects of the game to express their own personal style. Whether that's creating or finding their own dyzx, customising its abilities, or just tweaking their own profile. The game should provide players with the tools to be creative and that creativity feeds into gameplay... This is similar to how constructed decks in a TCG work. This also fuels exploration - discovering game elements from different pieces one bit at a time. Part of this toolbox is of course limitations - giving you only some parts, or imposing restrictions on how things fit together. 

* Simple interfaces, complex simulations - a variant of easy to learn hard to master (which is always good to have in general). Simple interfaces refers to UI, UX, controls (HCI in general) - information presented to the player should always be distilled and in the most useful representation possible. If something doesn't matter or is only relevant seldomly - hide it. Likewise controls should be simple 1 stick + 2-4 face buttons should be all you need. Feedback should be plentiful. Complex simulations is the innerworkings of the game, whether that is interactions between objects or systems, internal state or something else. Note that complex is not the same as complicated, ideally we should strive for elegant design, but allow for complexity in the rules. The end result is simple actions (verbs) have nuanced complex outcomes and both players can use simple inputs to drive complex systems in a contest. This pattern works well for multiplayer because the information sent between server and clients is simple too, but all complicated gameplay calculations are done on the server.

* Epic and fun - always focus on what makes the game more fun. It's about dynamic battles, clashes, zooming around and delivering powerful blows to the opponent. Make those things feel great, fun and game feel go hand in hand although not being the same thing. If the game has interesting mechanics but doesn't feel good it won't be fun.


# Production

Milestones - Each milestone focuses on 1 key feature and everything else is brought to a minimal workable level. At the end of the milestone there needs to a fully playable mini release.

Arenas - push new arenas and stage select ui to a future milestone to keep the scope of M1 small. There will be a bunch of new related code tasks such as arena collision and jumping.

Unit testing to compensate for QA. 

# Procedural Dyzk Generation

GAN is a no go - too complicated, questional results.

A better way to generate dyzk images could be to use vector graphics defined in polar coordinates, the image description could even be in vector only rasterised for rendering and calculations. Dyzx need to be radially symmetric the symmetry mode could be a part of the description (n repetitions, optional mirroring)

# Theme

I've always wanted to theme the game as modern day ghetto and maybe a bit futuristic tech. I.e. graffiti, street art, concrete and bricks for the ghetto part, shiny metal, neon electric for the tech.

In that vein I want dyzx to be spinning drones. Which supports other ideas like drones being AI controlled, or using dynamo to charge energe.

# Macro Mapping

The movement is just based on a stick, however abilities don't have strict mapping, each dyzk will have 2-4 arbitrary abilities (decisions in progress), so it would be nice of me to allow players to map them to whatever buttons they want. Let's call that step 2 (step one is getting the abilities in). What would be even better is to allow mapping buttons to a combination of actions, and even better than that is to map buttons to a timed sequences of actions which can her recorded in slow mo. This came out of consideration for accessibility and resulted into thoughts about programmable dyzx. You can have the 2-4 face buttons be just the abilities and all remaining buttons be special attacks, secret techniques etc. this opens other possibilities too where abilities can have multiple viable variations and players can use them however they like.

# Dynamic Camera

Camera has to move such that all dyzx are always in frame. When working with perspective camera we have to take into account the 3rd dimension. The camera is not a rectangle but a frustrum. Assuming constant FOV first we need to find the geometric center axis of the new frustrum, all coordinates can be transformed into a... 