The engine has various commands invoked on the command-line.
In fact, here they are listed out and nicely described!

# Wallop.Engine scene ...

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



# Wallop.Engine scene create ...

# Wallop.Engine scene import ...

# Wallop.Engine scene export ...

# Wallop.Engine scene reload ...

# Wallop.Engine scene info