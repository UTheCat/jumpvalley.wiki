# Character Movement

This is a breakdown of how character movement works in Jumpvalley.

By default, character movement in Jumpvalley is similar to character movement in [Flood Escape 2](https://www.roblox.com/games/738339342/LUMINANCE-Flood-Escape-2). This was done to make character movement be smooth and controllable with precision.

Jumpvalley's default movement scheme is mainly handled by [BaseMover.cs](https://github.com/UTheCat/jumpvalley/blob/main/src/core/Players/Movement/BaseMover.cs) (to be specific, the `BaseMover` class found within the script). `BaseMover` contains numerous properties that can be adjusted to customize the in-game/in-app character movement. This includes (but is not limited to):

### Directional scalars of movement

There are two "directional" scalars used by `BaseMover`:

- Forward "value" (If greater than 0, character should move forward. If less than 0, character should move backward.)
- Right "value" (If greater than 0, character should move to the right. If less than 0, character should move to the left.)

Combination of these two values gives you all the possible directions that the player can move parallel to the XZ plane in Godot.

### Other common properties that can be specified for an instance of `BaseMover`

- Climbing (BaseMover considers a character to either be climbing or not climbing)
- Jumping (making a character jump in Godot can be achieved by applying an initial upward velocity)
- Gravity (that the character experiences)
- Character speed (in meters per second)

## Subclasses of `BaseMover`

Subclasses can have themselves derive from `BaseMover` to fine-tune character movement even further.

## Character properties

*This is not finalized at the moment.*

First and foremost, it's useful to know some properties of the player's character in Jumpvalley. These are somewhat arbitraily set, but they've been fine-tuned to make movement smooth for a 3D platformer.

Here are some "default" properties of the player's character in Jumpvalley:

- **Mass:** 60 kg
- **Height:** 2 m (*2.001 m* if including collision margin)
- **Width (left to right):** 1 m (*1.001 m* if including collision margin)
- **Depth (front to back):** 0.5 m (*0.501 m* if including collision margin)
- **Acceleration and deceleration (while on the ground):** 300 m/s<sup>2</sup> (this value doesn't apply to up and down velocity)
- **Acceleration and deceleration (while in the air):** 200 m/s<sup>2</sup> (this value doesn't apply to up and down velocity)
- **Walk speed:** 10 m/s
- **Initial upward velocity on jump:** 25 m/s

Height, width, and depth as listed here are the dimensions of the character's collision hitbox, which is the main `CollisionShape3D` responsible for allowing the character to collide with things.

The collision margin (mentioned above) isn't part of this `CollisionShape3D`; instead, the margin is defined in the `CharacterBody3D` containing this `CollisionShape3D` as the `CharacterBody3D`'s safe-collision margin. To maintain character physics precision, the size of the safe-collision margin is set to the smallest value allowed by Godot, 0.001 meters.

Note that the "default" properties listed here are defined in [JumpvalleyPlayer.cs](https://github.com/UTheCat/jumpvalley/blob/main/src/app/JumpvalleyPlayer.cs). The code primarily responsible for handling character movement, [BaseMover.cs](https://github.com/UTheCat/jumpvalley/blob/main/src/core/Players/Movement/BaseMover.cs), lists the true defaults which are overriden by JumpvalleyPlayer.cs when the app starts.

## Calculating character movement within the Physics Process frame

Every physics process frame, a velocity is calculated. The velocity is then applied to the character by calling Godot's ```CharacterBody3D.MoveAndSlide()```.

Here's a flow chart to describe this: ![GetVelocity() flow chart](movement_velocity_flow_chart.svg)

## Climbing

![Front view of the box that allows the character to climb objects when a climbable PhysicsBody3D is intersecting with it](jumpvalley_climbing_area.svg)

<small>"Character" refers to the player's character. The box shown in this image extends away from the character.</small>

In Jumpvalley, the player can climb ```PhysicsBody3D```s that are marked "is_climbable". These objects have a boolean metadata entry named "is_climbable" set to ```true```.

For the current physics frame, the player can remain in the climbing state if the box shown above is intersecting a climbable ```PhysicsBody3D```. This document will refer to this box as the "Climbing Hitbox" for simplification purposes.

Here are some properties about the Climbing Hitbox:
- **Type:** `Area3D` (it's a Godot class)
- **Shape:** Box
- **Width:** 0.25 meters (from the left of the character to the right of the character)
- **Height:** from the bottom of the character's collision hitbox to half the height of the character's collision hitbox
- **Depth:** 0.1 meters (extends away from the very front of the character's collision hitbox)

### Getting the normal of the 3D object that the character is climbing

![Image showing the normal of the object that the character is climbing on and the character's potential move direction](climbing_up_and_down_v2.svg)

We need to figure out what normal the character is currently climbing (a normal is perpendicular to its corresponding face of a 3D object). For simplification purposes, we'll call this normal the "Ladder Collision Normal".

Godot's `ShapeCast3D` allows us to specify the "direction" that the shape-casting will go in. Therefore, we can use it in a way that's somewhat similar to using a ray-cast. `ShapeCast3D` actually has a method named `GetCollisionNormal` which will help us find out the Ladder Collision Normal.

The properties of the `ShapeCast3D` we'll use is the same as that of the Climbing Hitbox with these exceptions:
- It's a `ShapeCast3D` this time and not an `Area3D`
- An additional 1 meter is added to the `ShapeCast3D`'s height to prevent the player's character from getting stuck while climbing when at the very top or bottom of a ladder

For performance reasons, we'll only update this `ShapeCast3D`'s collision information every physics frame that the player's character is both on a climbable object and is trying to move. This is because `ShapeCast3D` collision calculations can be computationally expensive, according to the class's [documentation on the Godot website](https://docs.godotengine.org/en/stable/classes/class_shapecast3d.html#).

When using `ShapeCast3D.GetCollisionNormal()`, multiple different normals can be detected by the `ShapeCast3D` at a time. Because of this, we'll use the normal *belonging to a climbable object* that's closest to the character's collision hitbox. This is because in real life, climbing works by holding onto whatever objects are closest to you.

Once we find the normal that fits this description, we'll use this as the Ladder Collision Normal.

### Detecting whether to climb up or down based on user input

This gets slightly complicated, so bare with me.

Once we have the ladder collision normal, we can convert it to an angle we can use. This angle corresponds to the ladder collision normal. For simplification purposes, we'll call this angle the "ladder collision angle".

We only need the X and Z components of the ladder collision normal, so therefore, we can use trignometry that works for 2D objects to get the angle.

From a top view of the object, X coordinate would be X coordinate and Z coordinate would be Y coordinate.

Essentially, this is what we're working with:

![2D graph made in Desmos that shows the top view of the cylindrical ladder](cylinder_ladder_graph_edit.svg)

<small>2D graph made in Desmos that shows the top view of the cylindrical ladder</small>

Therefore, with the ladder collision normal, we can obtain the ladder collision angle using this formula:

$\theta=\arctan\left(\frac{y}{x}\right)$

where $\theta$ is the ladder collision angle, ${x}$ is the x-coordinate of the ladder collision normal, and ${y}$ is the z-coordinate of the ladder collision normal.

We'll also need the angle corresponding to the move direction. We'll call this angle the move angle.

Just like the ladder collision angle, we can obtain the move angle from the move direction using this formula:

$\theta_{2}=\arctan\left(\frac{y_{2}}{x_{2}}\right)$

where $\theta_{2}$ is the move angle, ${x_{2}}$ is the x-coordinate of the move direction, and ${y_{2}}$ is the z-coordinate of the move direction.

We'll need a third angle to determine whether or not. We'll call this angle $\theta_{3}$ and is the same as what $\theta$ is in this image:

![Image showing the normal of the object that the character is climbing on and the character's potential move direction](climbing_up_and_down_v2.svg)

This means $\theta_{3}\ =\ \theta_{2}\ -\ \theta$.

Now that we have $\theta_{3}$, this is how we'll determine whether or not the player should climb up or down given the current move direction and ladder collision normal:

Let's say $\theta$, $\theta_{2}$, and $\theta_{3}$ are all in radians.

If $\left|\theta_{3}\right|\le0.45\pi$ , we'll climb up. If $\left|\theta_{3}\right|\ge0.45\pi$, we climb down. If both of these are false, we don't climb up or down.

In other words, if it's visually clear that the move direction is:
- facing the ladder collision normal, we climb up
- facing away from the ladder collision normal, we climb down.

**Note:** Apparently, the algorithm described above for determining $\theta_{3}$ doesn't really work too well if one angle is in the 1st or 4th quadrant and the other angle is in the 2nd or 3rd quadrant. Luckily, Godot's Vector3 class has a `SignedAngleTo` method, making the calculation of $\theta_{3}$ easier for us. You just have to make sure that you rotate the ladder collision normal about the Y-axis by $\pi$ radians (180 degrees).

## Found issues with character movement?

Please note that Jumpvalley physics aren't really intended to be super realistic.

However, if you still find outstanding issues with character movement in Jumpvalley, feel free to [post an issue on the Jumpvalley repository](https://github.com/UTheCat/jumpvalley/issues/new).
