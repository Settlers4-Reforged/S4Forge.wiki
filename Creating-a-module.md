# What is a module?
A module is, in a broader sense, just a collection of smaller or larger fixes/features/modifications inside a .Net Library.

To create a module that Forge can load, create a uniquely named folder in `plugins/Modules/` of your Settlers 4 installation.
That folder is the home of your module.
A module is described by a `manifest.json` file.
An example manifest looks like this:
```json
{
  "name": "UX-Engine",
  "id": "UXEngine",
  "assets": {
    "uri": "https://uri.com/to/your/assets/"
  },
  "clearResidualFiles": false,
  "version": "1.0.0",
  "type": "Engine",
  "relationships": [
    {
      "id": "Forge",
      "optional": false,
      "manifest": "",
      "compatibility": {
        "minimum": "1.*",
        "verified": "1.1.0",
        "maximum": "2.0.0"
      }
    }
  ],
  "embedded": true
}
```
> See the Forge [SDK](https://github.com/Settlers4-Reforged/S4Forge.SDK) for further documentation on manifests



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

## Plugins
Plugins are smaller fixes/features/modifications.
They are the smallest unit of change to S4 and are independently toggleable

Ideally, a plugin should only change a single thing, like the zoom limit or the maximum unit count on a ferry 

A simple plugin looks like this:
```cs
public class MyPlugin : IPlugin {
  public void Activate(){
    // load and patch your changes here
  }

  public void Deactivate(){
    // unload and unpatch anything this plugin did
  }
}
```

To register this plugin:
```cs
  public void Initialize(Container injector) {
    // Make sure to register as a singleton, so that only one instance gets created
    injector.RegisterMany<MyPlugin>(Reuse.Singleton);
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

### Plugin loading and unloading
Plugins should correctly load and unload its patches and changes.
The order of plugin loading is not guaranteed, so you should check the application state before applying your changes
