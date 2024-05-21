# Game Settings

### How the game stores and handles user settings

A C# class named `SettingBase` is responsible for storing the value of a setting.

Because settings can be grouped into categories, another C# class, `SettingGroup`, is responsible for handling each group/category.

On the filesystem, the game's settings are stored in a JSON file. Whenever the user changes a setting, this file gets updated.

There's a class that auto-generates the settings menu based on how they're written in the game's code.
