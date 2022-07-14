# Examples

TODO

# Multi-instance Examples

TODO

# Commands
## scene ...

This command has the following optional arguments:

### --default-scene

Specifies the name of the default, empty scene. \
This is the scene that gets initially shown, assuming no other scene is yet loaded.

*Defaults to `__Default__`*


***
### --thread-policy-draw

Specifies the threading policy for the rendering loop.
Valid options are:
* SingleThread
* MultiThread

SingleThread sequentially renders each extension. \
MultiThread renders each extension in parallel.

*Defaults to `SingleThread`*


***
### --pkg-dir

Specifies the directory from which the engine will search for packages.

*Defaults to `./modules/`*


***
### --preload

Specifies a list of scene configuration files to pre-load into the scene store (cache)

*Defaults to an empty list.*


***
### --active-scene

Specifies the currently active scene. \
If the value supplied differs from the currently active scene, switches to the specified scene.

*Defaults the name of the default scene.*


***
### --thread-policy-update

Specifies the threading policy for the update loop.
Valid options are:
* SingleThread
* MultiThread

SingleThread sequentially updates each extension. \
MultiThread updates each extension in parallel.

*Defaults to `SingleThread`*




## scene create ...

This command controls the creation of scenes and resources within scenes.

The command has the following **required** arguments:

### --name

Specifies the name of the new scene.


***
The command has the following ***optional*** arguments:
***


### --clone

Bases a new scene on the scene with the specified name or configuration path.

*Defaults to the default scene. See: `scene --default-scene.`*




## scene import ...

This command imports a scene from a scene configuration.

The command has the following **required** arguments.


### --location

Specifies the scene configuration file to import.


***
The command has the following **optional** arguments.
***


### --name

Specifies the name of the imported scene.

*Defaults to the name of the scene within the configuration.*




## scene export ...

This command exports the scene to the specified configuration file.

The command has the following **required** arguments.

### --location

Specified the location to export the scene configuration to.


***
The command has the following **optional** arguments.
***


### --name

Specifies the name to export the scene with.




## scene reload ...

This command reloads the current scene and all resources contained therein.

**NOT YET IMPLEMENTED**



## scene reload module ...

This command reloads a module and all actors created from that module.

This command has the following **required** arguments.

### --moduleid

The ID of the module to reload.


***
The command has the following **optional** arguments.
***


### --keep-state

Specifies whether or not to retain the state of any actors using the specified module.

*Default value `false`*




## scene info

This command displays a friendly-string representation of the current scene configuration.