By default, Jumpvalley comes with physics layers that are as follows

| Layer # | Layer Name                     | Description                                                                                                                                            |
|---------|--------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1       | primary                        | The primary physics layer. Most, or even all, objects that can be collided with should be part of this layer.                                          |
| 2       | player                         | The physics layer for players' characters. Characters of players should be in this physics layer to ensure that players can't collide with each other. |
| 3       | moves_player_along_surface | Objects in this layer will move a player's character along the object's surface or act as a conveyor belt, provided that the object's *specified* linear or angular velocity is greater than zero. Note that objects *not* in this layer can still affect the player's velocity by "shoving" the player or moving the surface that the player is standing on in a way that makes the player travel downwards or upwards.                                                                            |
