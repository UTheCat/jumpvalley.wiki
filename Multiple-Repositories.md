As of 2025 Feb 21, all of Jumpvalley's code (including the core API and app-specific code) is all in one repository. While this reduces the effort needed to cross-test both components, having these split into different repositories would help make Jumpvalley's code more modular. Additionally, it would be faster to download only one of these components instead of all of them.

This document describes the approach that can be used to split Jumpvalley's code into multiple repositories.

## How Jumpvalley's code should be split

Jumpvalley's code, from highest level to lowest level, should be split into multiple repositories like this:

- One repository for the Jumpvalley App
    - Name: jumpvalley-app
    - This is the highest level component.
- One repository for the Jumpvalley Level Player
    - Name: jumpvalley-level-player
- One repository for the Jumpvalley Core API
    - Name: jumpvalley
    - This is the lowest level component.

### Jumpvalley Core API

Jumpvalley's Core API will stay in the first repository created for Jumpvalley.

For historical reasons, its repository name should be `jumpvalley`, not `jumpvalley-core`.

Of all components in Jumpvalley's entire codebase, Jumpvalley's core API should have the most backward-compatiblity.

### The Jumpvalley Level Player

The Jumpvalley Level Player is responsible for playing levels on the user's computer. This includes providing a user interface for a user to interact with a level such as controls and GUIs. The Jumpvalley Level Player builds on top of Jumpvalley's core API.

#### The Jumpvalley Level Player as its own component

Making Jumpvalley's Level Player be its own component makes it easier to integrate with other apps. For example, someone making a spinoff of [Flood Escape 2](https://www.roblox.com/games/738339342/Flood-Escape-2) on Godot may not need the code from the `jumpvalley-app` repository, and instead, may choose to integrate only the Jumpvalley Core API and Jumpvalley Level Player instead.

### Handling releases

Every release of Jumpvalley up to v0.5.0 has included changes to the core API. For this reason:
- The releases on the Jumpvalley Core API repository can stay
- Versioning of the Jumpvalley Core API will continue from v0.5.0 after splitting
