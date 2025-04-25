# What is a module?
A module is, in a broader sense, just a collection of smaller or larger fixes/features/modifications inside a .Net Library.

To create a module that Forge can load, create a uniquely named folder in `plugins/Modules/` of your Settlers 4 installation.
That folder is the home of your module.
A module is described by a `manifest.json` file.

An example manifest looks like this:
```json
{
  "name": "Debug Menu",
  "id": "debug-menu",
  "assets": {
    "uri": "Url to download release output assets, e.g. github release url"
  },
  "clearResidualFiles": true,
  "version": "1.0.0",
  "type": "plugin",
  "entryPoint": "DebugPlugin.dll",
  "relationships": [],
  "embedded": true
}
```
> See the Forge [SDK](https://github.com/Settlers4-Reforged/S4Forge.SDK) for further documentation on manifests and how to use the SDK to automatically create and update manifests

A basic example on how to define a module looks like this:
```cs
using Forge.Module;
using DryIoc;

public class MyModule : IModule {
  public string Name { get; } = "MyModule"

  public void Initialize(Container injector) {
    // Module initialization and plugin registration code here
  }
}
```

## Module lifecycle
S4Forge loads modules after loading its engines (todo: link).
It first collects all available modules, so that they can be available for dependency injection.
After it collected all modules, it runs the initialization method of each module.


### Initialization
The initialization method of a module is responsible for registering their plugins.
Engines and S4Forge then decide when those plugins are loaded.
> Generic plugins load directly after all modules are initialized, specialized plugins like e.g. ui mods are loaded when the respective engine decides, see the plugin interface documentation for more info about that
