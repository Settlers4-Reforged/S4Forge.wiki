# What is a plugin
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
## Plugin loading and unloading
Plugins should correctly load and unload its patches and changes.
The order of plugin loading is not guaranteed, so you should check the application state before applying your changes

## List of available plugin types:

| Type | Description |
| ---- | ----|
| `IPlugin` | Generic plugin that gets activated directly after module initialization |
| **UX-Engine** | See UX-Engine Wiki |
| **Net-Engine** | See Net-Engine Wiki |