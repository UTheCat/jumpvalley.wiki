Levels will be packaged into Godot .scn or .tscn files. They can be compressed so that they can be moved around the filesystem or the internet faster.

Levels are built with Godot nodes. The level itself is a root node, and this root node will contain child nodes that correspond to different components of the level. They include:

- Interactives
- Music
- StaticObjects
- Checkpoints
- Lighting

# Interactives

Node name: Interactives

This node contains nodes that can change state. Typically, the change in state occurs when the player interacts with the node in some way, such as touching or moving a 3D object.

*Note to self: Possibly make it so that certain parts of levels can be dynamically loaded here. This is useful as only loading the part of the level we currently need is a useful memory optimization. Perhaps have each part of a level be a "sub-level" that acts like a normal level, but as a component of the level that the player is actually playing. Maybe Levels can be an Interactive type as well, especially in the sense that the Level class would derive from the base Interactive class.*

# Music

Node name: Music

This node contains the directory paths of the level's music. It's organized into two sub-nodes that are direct children of the "Music" node:

- Primary Music (Node name: PrimaryMusic): The music that will be played when the player isn't in a music zone. This node can be omitted, and if that's the case, the primary lobby music will be used as the primary music instead.
- Music Zones (Node name: MusicZones): The music that's organized into music zones, specified regions that will each play their own music when the player is in the corresponding region.

# StaticObjects

Node name: StaticObjects

This node is a great place to put nodes that will always be present in the scene tree while the level is running. If a node won't change state while the level is running, this node is also a good place to put it.

# Checkpoints

Node name: Checkpoints

This is an interactive with a type name of `CheckpointSet`.

It holds the level's checkpoints, with the checkpoint at index 0 being the level's start point.

# Lighting

Node name: Lighting

Contains the nodes that specify the level's lighting. If you want the level to have its own `Environment` and `DirectionalLight3D` instances, you should specify it here.

- To specify an `Environment` instance to use when playing the level, set a metadata entry in the Lighting node named `level_environment` to an `Environment` instance of your choice.

- To specify a `DirectionalLight3D` to use when playing the level, add a `DirectionalLight3D` named `LevelDirectionalLight` as a child of the Lighting node.

# Additional Things

### Loading external levels from PCK files and resource files (.scn, .tscn, etc.)

Due to security concerns, it might be best to have levels be saved in a custom file format. This is because Godot packages (.pck files) can have scripts in the package. Additionally, Godot resource files (.scn, .tscn) can have scripts embedded into them, and loading these scene files normally (e.g. via Godot's  `ResourceLoader.Load()`) would run these embedded scripts.

For these reasons, getting these files from an unknown source and then running them could potentially run malicious code on your computer.

Therefore, the safest option for now is to only run levels under the Godot resource filesystem (anything under `res://`). This is because files located under `res://` are generally files that the developer has "trusted" to be loaded with the game.

See these issues for details:
- https://github.com/godotengine/godot-proposals/issues/4925

### Pausing a level

There will probably be the ability to pause a level.

If this happens, this will be done by having the code behind an Interactive sync up with the level's clock, which starts at 0 seconds and only runs when the level is actively being played (and not paused). This means that the player can exit the level or game past the beginning of the level, and when they want to come back, they can spawn back at the furthest checkpoint they've reached.
