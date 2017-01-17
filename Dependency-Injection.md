DEVIN has it's own flexible dependency injection system for the commands, events and pretty much anything you could possibly need. This was made to save more time and make the code more maintainable by eliminating constructors that would just contain the plugin and a few other things across multiple objects with the same values. Before we get into injecting out managers, plugins, and other stuff into our command classes and events, lets talk about the basics.

# Injector
Everything that goes into commands, events, and other objects comes from the injector. Each plugin is assigned it's own global injector which can be obtained like so:

```JAVA
public class MyPlugin extends JavaPlugin {

    @Override
    public void onEnable() {
        Injector injector = Devin.getInjector(this);
    }

}
```

