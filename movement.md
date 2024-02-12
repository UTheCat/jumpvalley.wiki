# Character Movement

This is a breakdown of how character movement works (or should work) in Jumpvalley.

Because Jumpvalley is essentially a Juke's Towers of Hell fangame, lots of movement logic borrows from Roblox's handling of character movement.

Thus, the character movement code in Jumpvalley contains a few similarities to Roblox's PlayerModule. Though, it's important to note that Jumpvalley's movement code is still structured quite differently from Roblox's PlayerModule.

Similar to how Roblox does it, there's a base class that's responsible for controlling a character. Some of its components include:

- Directional scalars of movement, including:
	- Forward (Backward if this number is negative)
	- Right (Left if this number is negative)

- Climbing
- Jumping (making a character jump in Godot can be achieved by applying an initial upward velocity).
- Gravity
- Character speed

Subclasses can then build on top of the base class to cater towards a specific type of controller hardware, (keyboard & mouse, touchscreen, controller, etc.).

## Calculating character movement within the Physics Process frame

Every physics process frame, a velocity is calculated. The velocity is then applied to the character by calling Godot's ```CharacterBody3D.MoveAndSlide()```.

Here's a flow chart to describe this: [GetVelocity() flow chart](https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1&title=movement_velocity.drawio#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FUTheDev%2Fjumpvalley%2Fmain%2Fdocs%2Fplayer%2Fmovement_velocity.drawio)

## Climbing

![Front view of the box that allows the character to climb objects when a climbable PhysicsBody3D is intersecting with it](jumpvalley_climbing_area.svg)

<small>"Character" refers to the player's character. The box shown in this image extends away from the character.</small>

In Jumpvalley, the player can climb ```PhysicsBody3D```s that are marked "is_climbable". These objects have a boolean metadata entry named "is_climbable" set to ```true```.

For the current physics frame, the player can remain in the climbing state if the box shown above is intersecting a climbable ```PhysicsBody3D```. This document will refer to this box as the "Climbing Hitbox" for simplification purposes. The Climbing Hitbox starts in the very front of the character's hitbox and extends away from the hitbox by 0.1 meters. The Climbing Hitbox's width is 0.2 meters and Climbing Hitbox's height is 2 meters (the height goes from the bottom of the character to half the height of the character).

### Getting the normal of the 3D object that the character is climbing

![Image showing the normal of the object that the character is climbing on and the character's potential move direction](climbing_up_and_down_v2.svg)

To determine the face of collision with the climbable object, we can use a raycast that starts from the front of the character's body and extends forward (relative to the character's rotation) by 0.25 meters. The raycast length is  greater than the depth of the Climbing Hitbox (0.1 meters) in case the shape of the object being climbed is not a rectangular prism.

Then, we can use Godot's ```Raycast3D.GetCollisionNormal()``` to get the face of the object that the raycast collided with, and therefore, the "normal (vector) that the player is climbing on" (as shown in the image of the cylindrical ladder with this text). For simplification purposes, this document will refer to this normal as the "ladder collision normal".

### Detecting whether to climb up or down based on user input

Once we have the ladder collision normal, we can convert it to an angle we can use. This angle corresponds to the ladder collision normal. For simplification purposes, we'll call this angle the "ladder collision angle".

We only need the X and Z components of the ladder collision normal, so therefore, we can use trignometry that works for 2D objects to get the angle.

From a top view of the object, X coordinate would be X coordinate and Z coordinate would be Y coordinate.

Essentially, this is what we're working with:

![2D graph made in Desmos that shows the top view of the cylindrical ladder](cylinder_ladder_graph_edit.svg)

<small>2D graph made in Desmos that shows the top view of the cylindrical ladder</small>

Therefore, with the ladder collision normal, we can obtain the ladder collision angle using this formula:

$\theta=\arctan\left(\frac{y}{x}\right)$

where $\theta$ is the ladder collision angle, ${x}$ is the x-coordinate of the ladder collision normal, and ${y}$ is the z-coordinate of the ladder collision normal.

In order to know whether or not to climb up or down based on user input, we will need to know if the player's move direction is facing the ladder or not. To find out, we'll need to take advantage of the raycast's hit/collision point returned by Godot's ```Raycast3D.GetCollisionPoint()```.

If the character's movement direction would change the character's position such that:

- the X-coordinate of the character gets closer to the X-coordinate of the collision point OR
- the Z-coordinate of the character gets closer to the Z-coordinate of the collision point

then we basically want to move "towards" the ladder, and so, we'll climb up.

In the edge case that the move direction would change the character's position such that:

- the difference between the character's X-coordinate and the collision point's X-coordinate remains the same OR
- the difference between the character's Z-coordinate and the collision point's Z-coordinate remains the same

we'll also climb up. Instead of climbing down, we climb up because in games like Juke's Towers of Hell and Flood Escape 2, two of the most played games in the obbying community, players climb up ladders more often than climbing down.

Otherwise, if none of the above four cases are true, we'll climb down.

*to-do: probably elaborate on this*
