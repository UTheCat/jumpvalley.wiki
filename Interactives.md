In Jumpvalley, an **interactive** is an object (typically a Godot node) that can change state (typically over time or by user input). All of these should be handled by the ```Interactive``` class in Jumpvalley, or by a class that inherits from it.

## Node-based interactives

Most of the time, Interactives will be based on Godot nodes.

Nodes that are interactives should use ```InteractiveNode```, the class that handles Interactives that operate off of specific Godot nodes, including their behavior, properties, and metadata. Each of these interactives should get their own instance of ```InteractiveNode```.

```InteractiveNode``` provides variables, methods, and events that help developers use the properties and metadata of Godot nodes to create game mechanics.

## Binding a node's metadata entry with a C# property

Metadata entries that will be used by a game mechanic derived from ```InteractiveNode``` should each be assigned its own C# property within that class. Changes to this property will also update its corresponding metadata entry with the new value. (to-do: make a class that handles this)

Avoid using ```GodotObject.SetMeta()``` to change the value of a metadata entry as this change cannot be easily detected without some logic that isn't the most performant.

Note to self: As of writing, Godot does not provide an easy way to respond to a change in a metadata entry's value (at least, to my knowledge). Therefore, this system has to be designed with this limitation in mind.
