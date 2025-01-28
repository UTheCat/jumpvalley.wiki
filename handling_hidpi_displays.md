# Handling HiDPI displays

## Feature status

As of v0.5.0, Jumpvalley implements this using Approach #3 as listed below.

## Introduction

Handling HiDPI displays in Jumpvalley is handled based on the [tips suggested in the Godot documentation](https://docs.godotengine.org/en/stable/tutorials/rendering/multiple_resolutions.html#hidpi-support).

Currently, the class that handles this is `HiDpiAdapter`.

## Current UI Scaling behavior

Two ways of implementing this are listed here.

A boolean variable `HiDpiAdapter.Enabled` is true when one of the approaches below should be used,
and false otherwise.

### Approach #1

- Uses `viewport` stretch mode when `HiDpiAdapter.Enabled` is true
- Window width is set to the smallest of these lengths:
    - Width of window's client area (e.g. when window isn't maximized or fullscreen)
    - 1920 pixels
    - Display width in pixels
    
- Window height is set to the smallest of these lengths:
    - Height of window's client area (e.g. when window isn't maximized or fullscreen)
    - 1080 pixels
    - Display height in pixels

### Approach #2

- In project settings:
    - Set `display/window/size/viewport_width` to 1920 pixels
    - Set `display/window/size/viewport_height` to 1080 pixels
    - Set `display/window/size/window_width_override` to 1152 pixels
    - Set `display/window/size/window_height_override` to 648 pixels
    - Set `display/window/stretch/aspect` to "Expand"
- Store initial viewport width defined in project settings in a variable named `initialViewportWidth`
- Store initial viewport height defined in project settings in a variable named `initialViewportHeight`
- Have a method named `ResizeViewport` that works like this:

```
ResizeViewport:
    if (NOT HiDpiAdapter.Enabled
        OR (
            window width <= initialViewportWidth
            AND window height <= initialViewportHeight
            )
        ):
        Set window stretch mode to 'disabled'
    else
        Set window stretch mode to 'canvas_items'
```

- `ResizeViewport` is called whenever
    - Window is resized (if `HiDpiAdapter.Enabled` is true)
    - `HiDpiAdapter.Enabled` is toggled

- The nice thing about the `canvas_items` stretch mode is that it doesn't affect 3D (according to the Godot documentation).
- 1920 pixels and 1080 pixels are used as maximum values since Jumpvalley's UI is currently designed using 1920x1080 resolution (it used to be 1152x648).

### Approach #3 (Currently in use)

- In project settings:
    - Set `display/window/size/viewport_width` to 1920 pixels
    - Set `display/window/size/viewport_height` to 1080 pixels
    - Set `display/window/size/window_width_override` to 1152 pixels
    - Set `display/window/size/window_height_override` to 648 pixels
    - Set `display/window/stretch/aspect` to "expand"
    - Set `display/window/stretch/mode` to "disabled"

- Expose a property in HiDpiAdapter (of type `int`) named `BaseDpi`. Default this property to 96 dots per inch since this is the screen DPI that Jumpvalley's GUI was originally designed with.
- Godot's DisplayServer singleton exposes a method named ScreenGetDpi(). Use it.
- Godot's Window class also exposes a property named ContentScaleFactor. Use it.
- `window` is a private attribute of `HiDpiAdapter` storing the window on the screen being affected by the `HiDpiAdapter`
- One may choose to set the `HiDpiAdapter.MaxContentScaleFactor` member property. This caps what `HiDpiAdapter.window.ContentScaleFactor` can be set to. Setting `MaxContentScaleFactor` to -1 (or any float less than zero) indicates that there should be no cap (which is the default).

- Have a method named `ResizeGui` in the HiDpiAdapter class that resizes the UI based on the current screen's DPI.

Code for ResizeGui method (where `window` is the window on the screen being affected):
```
ResizeGui():
    if Enabled:
        dpi = ScreenGetDpi()
        if (BaseDpi > 0 && dpi > BaseDpi):
            factor = dpi / BaseDpi

            if (MaxContentScaleFactor < 0) factor = min(factor, MaxContentScaleFactor)

            window.ContentScaleFactor = factor
            return
    
    window.ContentScaleFactor = 1
```

ResizeGui method is called whenever window is resized and `HiDpiAdapter.Enabled` is true.

## Placement in codebase

The code that handles this is under the `JumpvalleyApp` namespace.

Because apps that use Jumpvalley as a codebase may handle UI scaling differently, it makes sense to let the developers of such apps use the Godot API to handle UI scaling for their own apps.

## How the class that handles this can be used

The client can toggle HiDpiAdapter on and off.

**When on:** The logic mentioned in Current UI Scaling Behavior is used.

**When off:** Window stretching and the logic mentioned in Current UI Scaling Behavior are both disabled. Window width and height aren't capped by `HiDpiAdapter`.
