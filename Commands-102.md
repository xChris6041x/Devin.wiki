This wiki is for the people who want to go even more in depth into the DEVIN command framework and get the most out of what it has to offer.

# Local MessageSender
When registering commands, the `Commandable` can have it's own local [MessageSender](https://github.com/xChris6041x/Devin/wiki/Core-Introduction#message-sender). This MessageSender is used when sending a message using the `CommandResult` and this MessageSender is the one that is [injected](https://github.com/xChris6041x/Devin/wiki/Dependency-Injection). 

```JAVA
public class MyPlugin extends JavaPlugin {

    @Override
    public void onEnable() {
        CommandRegistrar cr = new CommandRegistrar(this, new MessageSender());
        cr.registerCommands(new MyCommands(), new MessageSender("LOCAL", "ERROR");
    }

}
```

# Custom ObjectParser
If the default supported data types are not enough to support the needs of the plugin, a custom `ObjectParser` can be made. Registering new `ObjectParser`s must be done in the `onLoad` method of the plugin. To create one you have to pass a `Class<?>` and the `ObjectParser` to `ObjectParsers.registerParser`. The object parser method takes an [ArgumentStream](https://github.com/xChris6041x/Devin/wiki/Commands-101#argumentstream), which has already been checked whether there is one next argument. In this example, an `ObjectParser` is made for getting a `World` object by name.

```JAVA
public class MyPlugin extends JavaPlugin {

    @Override
    public void onLoad() {
        ObjectParsers.registerParser(World.class, (args) -> {
            String name = args.next();
            World world = Bukkit.getWorld(name);
            if (world == null) {
                throw new IllegalArgumentException("World \"" + name + "\" does not exist.");
            }
            else {
                return world;
            }
       });
   }

}
```