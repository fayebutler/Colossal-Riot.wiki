Researching Bullet physics and how it can be integrated.

Looked into Bullet physics and created some tests for our original idea. (This wasn't used when we changed to a game).

Researching into game setups and steering behaviours.

Initially set up the BaseGameEntity -> Moving Entity -> Vehicle structure so there would be possibilities to expand into using moving entities without steering behaviours (projectiles, weapons, etc).

Set up the Steering Behaviours class (modified from Matt Buckland book) without the avoidance functions - to be set up later with the cell space partitioning

Helped merge the lua and state machine files with the Agent, police and rioter classes with Steering & entity classes.

Helped set up the draw and load matrices to shader in police and rioter classes, to be able to start visualising and refining behaviours.

Updated the steering behaviour calculate to a prioritized weighted sum technique, with an accumulator function and helped fixed wander behaviour.

Sorted checking for targets for pursuit and evade integration with lua.

Helped create the squad class and integrate it into the system.

Contributed to the colour selection implementation

Helped merge the path planning and set up the integration for vehicles to find a path and follow it.

Helped set up blockade function for the squads, including reordering a vector of walls by closest to the squad.

Created reach function to make sure agents could only attack agents within their "reach".

Fixing bugs with path planning and following.

Fixing bug that came from trying to normalise a vec3(0,0,0), put in checks for all normalised vectors.

Helped set up colours of squad with buttons and selection