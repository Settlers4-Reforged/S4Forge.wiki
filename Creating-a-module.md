# What is a module?
A module is, in a broader sense, just a collection of smaller or larger fixes/features/modifications inside a .Net Library.


A basic example on how to define a module looks like this:
```cs
using Forge.Module;
using DryIoc;

public class MyModule : IForgeModule {
  public string Name { get; } = "MyModule"

  public void Initialize(Container injector) {
    // Module initialization and plugin registration code here
  }
}
```

## Plugins
Plugins are smaller fixes/features/modifications.
They are the smallest unit of change to S4 and are independently toggleable

Ideally a plugin should only change a single thing, like the zoom limit or the maximum unit count on a ferry 

## Module lifecycle
S4Forge loads modules after loading its engines (todo: link).
It first collects all available modules, so that they can be available for dependency injection.
After it collected all modules, it runs the initialization method of each module.


### Initialization
The initialization method of a module is responsible for registering their plugins.
Engines and S4Forge then decide when those plugins are loaded.
> Generic plugins load directly after all modules are initialized, specialized plugins like e.g. ui mods are loaded when the respective engine decides, see the plugin interface documentation for more info about that

