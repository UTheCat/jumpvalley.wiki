Levels will be packaged into Godot .scn or .tscn files. They can be compressed so that they can be moved around the filesystem or the internet faster.

In case a user wants to package the contents of a level (other than its info file) into a Godot package (PCK file), they may do so, and Jumpvalley will try to load it if the name of the Godot package is specified in the info file.

*Note to self: Look into export presets for optimal ways to do this, and in particular, the "export selected scenes and dependencies" option under Export Mode in Resources.*

Levels are built with Godot nodes. The level itself is a root node, and this root node will contain child nodes that correspond to different components of the level. They include:

- Interactives
- Music
- Static Objects
- Start Point

# Interactives

Node name: Interactives

This node contains nodes that can change state. Typically, the change in state occurs when the player interacts with the node in some way, such as touching or moving a 3D object.

*Note to self: Possibly make it so that certain parts of levels can be dynamically loaded here. This is useful as only loading the part of the level we currently need is a useful memory optimization. Perhaps have each part of a level be a "sub-level" that acts like a normal level, but as a component of the level that the player is actually playing. Maybe Levels can be an Interactive type as well, especially in the sense that the Level class would derive from the base Interactive class.*

# Music

Node name: Music

This node contains the directory paths of the level's music. It's organized into two sub-nodes that are direct children of the "Music" node:

- Primary Music (Node name: PrimaryMusic): The music that will be played when the player isn't in a music zone. This node can be omitted, and if that's the case, the primary lobby music will be used as the primary music instead.
- Music Zones (Node name: MusicZones): The music that's organized into music zones, specified regions that will each play their own music when the player is in the corresponding region.

# Static Objects

Node name: StaticObjects

This node is a great place to put nodes that will always be present in the scene tree while the level is running. If a node won't change state while the level is running, this node is also a good place to put it.

# Start Point

Node name: StartPoint

Node type: Node3D (or anything that derives from it)

When the player gets spawned into the level at its very beginning, they will be teleported to this Node3D's exact global position and rotation.

# Additional Things

### Pausing a level

There will probably be the ability to pause a level.

If this happens, this will be done by having the code behind an Interactive sync up with the level's clock, which starts at 0 seconds and only runs when the level is actively being played (and not paused). This means that the player can exit the level or game past the beginning of the level, and when they want to come back, they can spawn back at the furthest checkpoint they've reached.
