# About
The Scene Switcher is the custom scene loader for OpenSuspect. Using a custom loader, we can easily keep track of which scenes are loaded, and navigate between them.

# Planned Features
* Instancing multiple iterations of the same scene.
* Setting a timeout when a scene is overlayed, so it unloads after the time.

# Functions
### back() -> void
Goes back a scene, based on the order in sceneOrder. The function will instead call the function "_onBack" on the base scene, if the current scene matches lowestScenePath. The lowestScenePath is always at the front of sceneOrder.

### setBase(scene: Node, lowest: String) -> void
Sets the base scene to a currently loaded scene. Should only be used if baseScene is unset. Lowest defines the path to set lowestScenePath.

This function is specifically for setting the baseScene from a scene already instanced in the editor. After baseScene is set, switchBase() should be called instead to change the base scene.

### switchBase(path: String, lowest: String) -> void
Switches out the base scene for the one defined in path. Lowest defines the path to set lowestScenePath. If the lowest is different then the path, it creates a new CanvasLayer and parents the lowest scene to the CanvasLayer.

### overlay(path: String) -> void
Adds the scene specified by it's resource path. If a CanvasLayer doesn't yet exists it creates it.
Adds the new path as a child of the CanvasLayer. All other child scenes are 
hidden, and the newly overlayed scene is shown. If the scene is already loaded, it is just shown instead. 
The _focus method, if it exists, is run on the scene.

### preloadOverlay(path: String) -> void
Similar to overlay(), except the scene is loaded in the background, and not shown. The _focus method is not run on the scene either.

# Features
### _focus()
When an overlay scene is switched to, if the scene has the _focus() method, the scene switcher will run it. This is useful for refreshing UI elements that otherwise would only refresh on _ready().

### _onBack()
When back() is run, and the current scene path is equal to lowestScenePath, if the base scene has the _onBack() method, it will be run.

### "ui_cancel"
The shortcut "ui_cancel", currently mapped to escape, will always run back().