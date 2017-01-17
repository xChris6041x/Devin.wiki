DEVIN has it's own flexible dependency injection system for the commands, events and pretty much anything you could possibly need. This was made to save more time and make the code more maintainable by eliminating constructors that would just contain the plugin and a few other things across multiple objects with the same values. Before we get into injecting out managers, plugins, and other stuff into our command classes and events, lets talk about the basics.

# Injector
Everything that goes into commands, events, and other objects comes from the injector. Each plugin is assigned it's own global injector which can be obtained like so:

```JAVA
public class MyPlugin extends JavaPlugin {

    @Override
    public void onEnable() {
        Injector injector = Devin.getInjector(this); // Global Injector
        Injector localInjector = new Injector(); // Local Injector.
    }

}
```

## Adding Injections
Injections are the objects that are going to be injected into your objects. You can either add one with a name or without one. If the injection has a name, the name of the field in every object must match that name. This is useful for when you need multiple objects of the same type, since each injection needs a unique name and type pair. If you do not include a name, then the fields can be named whatever you want them to be.

```JAVA
public class MyPlugin extends JavaPlugin {

    private SomeManager manager;
    private ThingManager thingManager;

    @Override
    public void onEnable() {
        manager = new SomeManager();
        
        Injector injector = Devin.getInjector(this); // Global Injector
        injector.add(manager); // Injections without a name
        injector.add(thingManager, "thingManager"); // Named injection
    }

}
```
 
