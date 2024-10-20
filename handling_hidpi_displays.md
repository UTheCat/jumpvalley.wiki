# Handling HiDPI displays

## Feature status

This feature hasn't been implemented yet, but is planned.

## Summary

Handling HiDPI displays in Jumpvalley is handled using the [tips suggested in the Godot documentation](https://docs.godotengine.org/en/stable/tutorials/rendering/multiple_resolutions.html#hidpi-support).

## Current UI Scaling behavior

Jumpvalley currently applies a simple approach to making the UI not become too small on HiDPI displays.

This approach:
- Uses `viewport` stretch mode
- Window width is set to the smallest of these lengths:
    - Width of window's client area (e.g. when window isn't maximized or fullscreen)
    - 1920 pixels
    - Display width in pixels
    
- Window height is set to the smallest of these lengths:
    - Height of window's client area (e.g. when window isn't maximized or fullscreen)
    - 1080 pixels
    - Display height in pixels

1920 pixels and 1080 pixels are used as maximum values since Jumpvalley (the app) is supposed to render 3D objects using a max window width of 1920 px and max window height of 1080 px.

## Placement in codebase

The code that handles this is under the `JumpvalleyApp` namespace.

Because apps that use Jumpvalley as a codebase may handle UI scaling differently, it makes sense to let the developers of such apps use the Godot API to handle UI scaling for their own apps.

## How the class that handles this can be used

Currently, the class that handles this is `HiDpiAdapter`.

The client can toggle HiDpiAdapter on and off.

**When on:** The logic mentioned in Current UI Scaling Behavior is used.

**When off:** Window stretching and the logic mentioned in Current UI Scaling Behavior are both disabled. Window width and height aren't capped by `HiDpiAdapter`.
