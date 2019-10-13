# Launching a GUI

The window inherits off `QMainWindow`, so the syntax is the exact same for the most part. Other than the way it's launched, it's been built to be fully compatible with existing `QMainWindow` widgets.

This is the most basic example of how the class works. With no extra parameters, this will launched in Maya and Nuke as a docked widget.

    class NewWindow(VFXWindow):
        WindowID = 'my_new_window'
        WindowName = 'My New Window'
        WindowDockable = True
        def __init__(self, parent=None, **kwargs):
            super(VFXWindow, self).__init__(parent, **kwargs)

            # Perform setup here

    if __name__ == '__main__':
        NewWindow.show()

### Window ID
To handle the automatic cleanup, each window can be given a unique `WindowID` attribute. It deals with saving the previous position and dimensions of the window between sessions, and automatically closing any window that's launched a second time.

### Window Title
It's recommended to set the `WindowName` attribute to give the window a title. While `self.setWindowTitle` can be used (and effort has been made to make sure it works correctly), there's a chance some interfaces may not be able modify the title once the GUI is running.

# Current Application

The currently loaded program can be accessed by an attribute. For every window, `self.maya`, `self.nuke`, `self.houdini` and `self.standalone` can be checked.

# Callbacks

Any callback is automatically closed if the window is closed or it crashed. So it's definitely recommended to create them with the provided ways. Groups can be provided if a requirement is to re-apply multiple at the same time (such as callbacks on the currently selected object).

These are mostly wrappers around the built in APIs, so the inputs should be the same. To remove callbacks, `self.removeCallbacks(group=None)` is used.


    if self.maya:
        self.addCallbackScene('kAfterNew', self.newScene, group='sceneNew')
    elif self.nuke:
        self.addCallbackOnCreate(self.newScene, nodeClass='Root', group='sceneNew')

## Maya

    self.addCallbackEvent(callback, func, clientData=None, group=None)
    self.addCallbackNode(callback, node, func, clientData=None, group=None)
    self.addCallbackAttributeChange(node, func, clientData=None, group=None)
    self.addCallbackAttributeAddOrRemove(node, func, clientData=None, group=None)
    self.addCallbackNodeRename(node, func, clientData=None, group=None)
    self.addCallbackNodeDirty(node, func, clientData=None, group=None)
    self.addCallbackNodeDirtyPlug(node, func, clientData=None, group=None)
    self.addCallbackUuidChange(node, func, clientData=None, group=None)
    self.addCallbackKeyableChange(node, func, clientData=None, group=None)
    self.addCallbackNodeRemove(node, func, clientData=None, group=None)
    self.addCallbackScene(callback, func, clientData=None, group=None)
    self.addCallbackJobEvent(callback, func, group=None, runOnce=False)
    self.addCallbackJobCondition(callback, func, group=None, runOnce=False)
    self.addCallbackNodeTypeAdd(func, nodeType='dependNode', clientData=None, group=None)
    self.addCallbackNodeTypeRemove(func, nodeType='dependNode', clientData=None, group=None)
    self.addCallbackTimeChange(func, clientData=None, group=None)
    self.addCallbackForceUpdate(func, clientData=None, group=None)
    self.addCallbackConnectionAfter(func, clientData=None, group=None)
    self.addCallbackConnectionBefore(func, clientData=None, group=None)

## Nuke

    self.addCallbackOnUserCreate(func, nodeClass=None, group=None)
    self.addCallbackOnCreate(func, nodeClass=None, group=None)
    self.addCallbackOnScriptLoad(func, nodeClass=None, group=None)
    self.addCallbackOnScriptSave(func, nodeClass=None, group=None)
    self.addCallbackOnScriptClose(func, nodeClass=None, group=None)
    self.addCallbackOnDestroy(func, nodeClass=None, group=None)
    self.addCallbackKnobChanged(func, nodeClass=None, group=None)
    self.addCallbackUpdateUI(func, nodeClass=None, group=None)


# Signals

Signals can be handled in the same way as callbacks, with an option for pausing them. Pausing removes and recreates them, so alternate ways are recommended if performance is important.

    # Add the signal
    self.signalConnect(inputWgt.textChanged, self.func, group='textChanged')

    # Pause the signal
    with self.signalPause('textChanged'):
        inputWgt.setText('did not trigger')
    inputWgt.setText('did trigger')

    # Remove the signal
    self.signalDisconnect('textChanged')
    inputWgt.setText('did not trigger')

# Deferred Execution

Each program has different ways to defer execution, so it is all wrapped under `self.deferred(func)`. If the program does not support for deferring, then calling `self.deferred` will just execute the function straight away.

# Window Style

It's possible to map the user interface colours to that of an application using `self.setWindowPalette(program, version=None)`.

**Important:** Only do this on standalone windows, as it changes the _entire_ application. While it might be fun having Maya look like Nuke, it actually breaks a lot of functionality.

    if self.standalone:
        self.setWindowPalette('Maya', 2018)

# Parent to Window

As each window needs to clean its own callbacks up, a special way must be used to insert windows inside other windows. 

### Parented inside VFXWindow

Use `ChildWindow.instance(self)` inside the parent window to get the properly set up window.

### Parented inside other widget (not recommended)

Make sure `VFXWindow.clearWindowInstance(ChildWindow.WindowID)` is called when the widget closes.

    class ContainerWindow(VFXWindow):
        def __init__(self, parent=None, **kwargs):
            super(VFXWindow, self).__init__(parent, **kwargs)

            self.setCentralWidget(ChildWindow.instance(self).centralWidget())