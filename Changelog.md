# 1.1.0
### Features
* Blender support

### Changes
* `setWindowPalette` is disabled by default in Maya and Nuke (previously tools would have to manually add in this check).

# 1.0.0
### Features
* Maya support (with docked and dialog windows)
* Nuke support (with docked windows)
* Houdini support
* Standalone support
* Automatically save/restore window position
* Move window to screen if out of bounds (windows only)
* Keep track of callbacks to remove groups if required, and clean up on window close
* Keep track of signals to remove groups if required
* Display a popup message that forces control
* Set palette to that of another program
* Auto close if opening a duplicate window
* Close down all windows at once