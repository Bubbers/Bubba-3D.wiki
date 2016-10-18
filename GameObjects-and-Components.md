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
in the three dimensional game world and a vector of `Component`s. The `Component`s give the `GameObject`
purpose and function. Without them, the `GameObject` can not interfere with nor be seen by the rest of game world.
For instance, in the [Render your first mesh](Render your first mesh) the component `StandardRender` is used to have the mesh rendered at the position of the `GameObject`. If we wanted to make the mesh move we would add a Component that updates the `GameObject`s position.

Update and render
-----------------
Mechanically all this logic is performed by calling `update( ... )` and `render( ... )` on each `GameObject` in the scene
each frame. Each `GameObject` will then call `update( ... )` of each of its Components. A `GameObject` can only have one `RenderComponent` and as such only that component will be called with render( ... ).

Besides `update( ... )` there are callback calls for events such as `onDeath( ... )` and `onCollision( ... )` on each `Component`. A complete list of all functions that can be overriden can be found in the `IComponent` header file.

IComponent vs IRenderComponent
------------------------------

Example
-------