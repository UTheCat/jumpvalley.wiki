# The Player's Camera

In Jumpvalley, the player's camera can be controlled in 3 modes:

- First person
- Third person without Fast-Turn
- Third person with Fast-Turn

Here's a rough outline of how this is implemented.

## Fast-Turn

Fast-Turn is a character rotation mode that makes the character always face in the direction that the camera is facing. If the player is playing with a trackpad or mouse, their cursor gets locked at the center of their screen while Fast-Turn is enabled.

In Jumpvalley, this is toggled by pressing Left-Shift on a keyboard. If Jumpvalley ends up supporting mobile, there will be a button on the user's screen for this on mobile devices too.

Fast-Turn is similar to the character rotation mode from [Flood Escape 2](https://www.roblox.com/games/738339342/Flood-Escape-2) known as "Shift-Lock". The difference is that is that unlike in Flood Escape 2, Jumpvalley's Fast-Turn has no camera offset to the right (by default).

## First person

When the camera is in first person, the camera is positioned at the center of the character's head. Just like when Fast-Turn is enabled, the character will always be facing in the same direction the camera is facing when the camera is in first person.

## Third person without Fast-Turn

In third person, the camera is still going to be focused on the camera's head. However, the camera is going to be a certain distance away from the head and can be panned to look at the head from different directions.

## Third person with Fast-Turn

This mode of the camera is the same as third-person without Fast-Turn, except with Fast-Turn enabled. There is no difference in the positioning of the camera, but the player will still be facing whatever direction the camera is facing in this mode.

## Calculating Rotation and Position

Player input can only change the yaw and pitch angles of the camera. The camera's roll angle is not affected by player input.

Rotation of the camera is based on what the orientation would look like at the center of the object that the camera is focusing on.

In first person, the camera's position in world space is the same as the position of the object that the camera is focusing on.

Third person is achieved by:

1. Rotating a 3D plane based on the yaw, pitch, and roll angles of the camera.
2. Offsetting the Z-coordinate of a point within the rotated 3D plane (in this case, the point is the camera's position)

The yaw, pitch, and roll of the camera should remain unchanged after these two steps. Additionally, you would then have the position of the camera in world space.
