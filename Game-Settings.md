# Game Settings

### How the game stores and handles user settings

A C# class named `SettingBase` is responsible for storing the value of a setting.

Because settings can be grouped into categories, another C# class, `SettingGroup`, is responsible for handling each group/category.

Both `SettingGroup` and `SettingBase` inherit from the Godot `Node` class to take advantage of the node parent-child system in Godot.

On the filesystem, the game's settings are stored in a JSON file. Whenever the user exits the game, the settings file is updated (as long as the game doesn't crash before this happens).

There's a class that auto-generates the settings menu based on how they're written in the game's code.

### The settings JSON file

The settings JSON file stored on the user's filesystem is formatted like this:

```json
{
    "[setting group ID]": {
        "settings": {
            "[setting ID]": "[setting value]"
        },

        "subgroups": [

        ]
    }
}
```
where the subgroups list contains a list of nested setting groups.
