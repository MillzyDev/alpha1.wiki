# Setting up a project
It is highly recommended that you use a build automation tool, such as CMake or Xmake, when making a project.

Before setting up a project, please make sure you have all the [prerequisites](./prerequisites).

## Project Configuration
1. In your build tool, ensure that you have `-fdeclspec` set as a (shared library) linker flag.
2. Add libil2cpp and the [alpha1 shared headers](../shared) added to your include path.
3. Make sure configure the project to link against `alpha1.dll`, and add its location to your link directories.

## Exporting Functions
alpha1 interacts with your mod by calling specific undecorated exported functions. This means that any of these "modloader functions" must be marked as `extern "C" __declspec(dllexport)`. Most of these functions are optional, and are not required to be defined.

### get_info (required)
```cpp
#include "modloader.hpp"

#define MOD_API extern "C" __declspec(dllexport)

static mod_info my_mod("My Mod", "0.1.0", "Me"); 

MOD_API void get_info(mod_info *info) {
    *info = my_mod;
}
```
`get_info` is the only required modloader function. If alpha1 is not able to find it, the mod will be marked as failed and will not load.

It takes a pointer to an instance of `mod_info`, a struct containing the name, version, and author of the mod.
For correct usage, please assign your own instance of mod info to the dereferenced value of the parameter or copy the values to the existing instance. The former is more ideal, since the mod_info is also required to construct a logger instance.

### load
```cpp
#define MOD_API extern "C" __declspec(dllexport)

MOD_API void load() {
    ...
}
```
`load` is called once alpha1 has fully loaded and initialised your mod. It is recommended that function hooks are created here.
This is run before the main game loop starts,.

### start
```cpp
#define MOD_API extern "C" __declspec(dllexport)

MOD_API void start() {
    ...
}
```
`start` is called when the first `Start()` functions are called, when the active scene changes. This is at the very start of the main gameloop. It is only called once during the game's runtime.

### scene_loaded
```cpp
#define MOD_API extern "C" __declspec(dllexport)

MOD_API void scene_loaded(int scene_handle, int mode) {
    ...
}
```
`scene_loaded` is called for every invocation of `Internal_SceneLoaded`, when a new scene has finished loading. This is able to be called multiple times.

### scene_unloaded
```cpp
#define MOD_API extern "C" __declspec(dllexport)

MOD_API void scene_unloaded(int scene_handle) {
    ...
}
```
`scene_unloaded` is called for every invocation of `Internal_SceneUnloaded`, when a new scene has finished unloading. This is able to be called multiple times.

### quit
```cpp
#define MOD_API extern "C" __declspec(dllexport)

MOD_API void quit() {
    ...
}
```
`quit` is called when `Internal_ApplicationQuit` is invoked, when the game begins to quit. This is only called once during the game's runtime. It is recommended that any necessary clean up actions, e.g. saving files, flushing streams...etc. be done here.

## Logger