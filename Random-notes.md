# Design

Player colors - red, blue, green, yellow

Direction arrow - every action should have immediate feedback, if moving is slow, there should be visual indication

Early feedback was that there's not much to do out of combat / (there was no reason to engage in combat either). Another problem I had in previous version was abilities had individual cooldowns which made it difficult to track, one possible solution to both of these issues is have the player gain energy by doing something (e.g. collect stuff) 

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