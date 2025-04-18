As of 2025 Feb 21, all of Jumpvalley's code (including the core API and app-specific code) is all in one repository. While this reduces the effort needed to cross-test both components, having these split into different repositories would help make Jumpvalley's code more modular. Additionally, it would be faster to download only one of these components instead of all of them.

This document describes the approach that can be used to split Jumpvalley's code into multiple repositories.

### Status as of 2025 Feb 28

This is currently on hold because .NET version 8 and higher enforces signature verification of [NuGet](https://nuget.org) packages by default. While signature verification helps with verifying the authenticity of downloaded NuGet packages, the mechanism for doing this requires that the NuGet packages be signed with an X.509 certificate issued by a public certificate authority. I planned to implement the stuff listed in the sections below using packages uploaded to NuGet, but because the [certificate authorities trusted by default](https://learn.microsoft.com/en-us/security/trusted-root/participants-list) charge a hefty price for X.509 certificates, this isn't something that's viable at the moment. Sorry y'all.

## How Jumpvalley's code should be split

Jumpvalley's code, from highest level to lowest level, should be split into multiple repositories like this:

- One repository for the Jumpvalley App
    - Name: `jumpvalley-app`
    - This is the highest level component.
- One repository for the Jumpvalley Level Player
    - Name: `jumpvalley-level-player`
- One repository for the Jumpvalley Core API
    - Name: `jumpvalley`
    - This is the lowest level component.

### Jumpvalley Core API

Jumpvalley's Core API will stay in the first repository created for Jumpvalley.

For historical reasons, its repository name should be `jumpvalley`, not `jumpvalley-core`.

Of all components in Jumpvalley's entire codebase, Jumpvalley's core API should have the most backward-compatiblity.

Classes in Jumpvalley's Core API will be in the ```Jumpvalley.Core.*``` namespaces.

### The Jumpvalley Level Player

The Jumpvalley Level Player is responsible for playing levels on the user's computer. This includes providing a user interface for a user to interact with a level such as controls and GUIs. The Jumpvalley Level Player should utilize Jumpvalley's core API.

The repository for this component should be named `jumpvalley-level-player`.

Classes for Jumpvalley's level player will be in the ```Jumpvalley.LevelPlayer.*``` namespaces.

#### The Jumpvalley Level Player as its own component

Making Jumpvalley's Level Player be its own component makes it easier to integrate with other apps. For example, someone making a spinoff of [Flood Escape 2](https://www.roblox.com/games/738339342/Flood-Escape-2) on Godot may not need the code from the `jumpvalley-app` repository, and instead, may choose to integrate only the Jumpvalley Core API and Jumpvalley Level Player instead.

### The Jumpvalley app-specific code

The "Jumpvalley App" component contains the code that's intended to be specific to the Jumpvalley application. Its name should be `jumpvalley-app`.

Quirks specific to the app (such as a menu that's designed and coded a specific way) should go in this repository. While the code for such quirks could be used in other apps, significant modifications may need to be made for things to look different to the end user.

Code in `jumpvalley-app` should utilize Jumpvalley's core API and the Jumpvalley Level Player.

Classes intended specifically for the Jumpvalley app will be in the ```Jumpvalley.App.*``` namespaces.

### Handling releases

Every release of Jumpvalley up to v0.5.0 has included changes to the core API. For this reason:
- The releases on the Jumpvalley Core API repository can stay
- Versioning of the Jumpvalley Core API will continue from v0.5.0 after splitting

### Testing changes to the Core API using higher level components

In certain situations, it may be convienient to test changes to Jumpvalley's core API using the Jumpvalley Level Player or the Jumpvalley app-specific code. In this case, you'll probably need to have local versions of the Core API and whatever components depend on it.

You could have the repositories for such components be in the same folder, like what [Osu](https://github.com/ppy/osu/tree/master) does.

### Example approach

- `jumpvalley-app` and `jumpvalley-level-player` add `jumpvalley` (the core API) as a dependency
- `jumpvalley-level-player` exposes a bunch of start-up parameters. These are analogous to program arguments. `jumpvalley-app` can use this to start `jumpvalley-level-player` in multiple different ways.
