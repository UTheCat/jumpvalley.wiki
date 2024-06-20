In Jumpvalley, an **interactive** is an object (typically a Godot node) that can change state (typically over time or by user input). All of these should be handled by the ```Interactive``` class in Jumpvalley, or by a class that inherits from it.

## Node-based interactives

This is what a sample interactive that operates off of a Godot node looks like:

![Tree structure of an Interactive in Jumpvalley](interactives_structure.png)

- ```InteractiveRootNode``` is the root node of the interactive.

The root node has a child node whose name begins with `_Interactive`. We'll call this child node the "node marker". The node marker tells the game that the root node belongs to an interactive and has some properties in its metadata that you can use to customize the interactive.
- In its metadata:
    - ```type``` is the name of the C# class that will be operating the interactive.
    - ```property1``` and ```property2``` are sample properties. They can be named whatever you want (other than `type` since it's already taken). Use these to define custom properties for an interactive instead of using custom Godot properties since they cannot be serialized when exported to a .scn file (to my knowledge).
- The node marker doesn't have to be exactly named `_Interactive`. As long as its name begins with `_Interactive`, it should work.

Most of the time, Interactives will be based on Godot nodes.

Nodes that are interactives should use ```InteractiveNode```, the class that handles Interactives that operate off of specific Godot nodes, including their behavior, properties, and metadata. Each of these interactives should get their own instance of ```InteractiveNode```.

```InteractiveNode``` provides variables, methods, and events that help developers use the properties and metadata of Godot nodes to create game mechanics.

### Using built-in node properties

To use a property that's already built-in to a specific Godot node, in most cases, you should directly access and modify that property. ```InteractiveNode``` has a variable named ```ActualNode``` to help you with this.

### Binding a node's metadata entry with a C# property

Metadata entries that will be used by a game mechanic derived from ```InteractiveNode``` should each be assigned its own C# property within that class. Changes to this property will also update its corresponding metadata entry with the new value. (to-do: make a class that handles this)

Avoid using ```GodotObject.SetMeta()``` to change the value of a metadata entry as this change cannot be easily detected without some logic that isn't the most performant.

Note to self: As of writing, Godot does not provide an easy way to respond to a change in a metadata entry's value (at least, to my knowledge). Therefore, this system has to be designed with this limitation in mind.
