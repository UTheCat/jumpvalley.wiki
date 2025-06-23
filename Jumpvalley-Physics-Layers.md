By default, Jumpvalley comes with physics layers that are as follows

| Layer # | Layer Name                     | Description                                                                                                                                            |   |   |
|---------|--------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|---|---|
| 1       | primary                        | The primary physics layer. Most, or even all, objects that can be collided with should be part of this layer.                                          |   |   |
| 2       | player                         | The physics layer for players' characters. Characters of players should be in this physics layer to ensure that players can't collide with each other. |   |   |
| 3       | moving_platform_no_move_player | Objects in this physics layer can't move players' characters on their own.                                                                             |   |   |