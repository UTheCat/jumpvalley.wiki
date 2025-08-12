This document outlines how swimming physics should be done in Jumpvalley.

Basically, we're trying to replicate what's being done in [Flood Escape 2](https://www.roblox.com/games/738339342/LUMINANCE-Flood-Escape-2).

## Default control scheme

`E` to dive

`Spacebar` to swim up

## As it relates to level development

The player's character should be able to swim in `AreaBody3D`s marked as swimmable.

"Marked as swimmable" means that the `PhysicsBody3D` contains a boolean metadata entry named `is_liquid` whose value is set to true.

The character will be in swim state when the center of its head is submerged in a liquid.

## How to implement in Jumpvalley

- BaseMover will handle swimming in Jumpvalley.
- A new body state, `BaseMover.BodyState.Swimming` will be added. 
