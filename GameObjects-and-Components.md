GameObjects and Components
==========================
It is time to delve into what GameObjects and Components actually are.
So far they have been used to handle our mesh, but no explanation to what
there purpose is has been given. This together with the concept of Components
will be discussed in this part.

Most basic object in the game-world
-----------------------------------
In the game logic, the most basic construct is a single `GameObject`. Anything that is represented
in some way in the game has a `GameObject` as base.

Each `GameObject` consists of a model matrix that holds information about position, rotation and scale
in the three dimensional game world and a vector of Components. The Components give the GameObject
purpose and function. Without them, the `GameObject` can not interfere with nor be seen by the rest of game world.
For instance, in the "Render