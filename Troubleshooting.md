Here are some situations you may have encountered and how to fix them:

**I'm using Jumpvalley on Linux using Wayland. Why is Jumpvalley's refresh rate capped at my monitor's refresh rate?**

Your desktop environment might not support the Wayland tearing protocol (see [the relevant Gnome Mutter issue](https://gitlab.gnome.org/GNOME/mutter/-/issues/2517) for details). If this is the case, try running Jumpvalley using X11 by running Jumpvalley with the `--display-driver x11` option. You could also use a different desktop environment which supports tearing on Wayland such as [KDE Plasma](https://kde.org/plasma-desktop/).
