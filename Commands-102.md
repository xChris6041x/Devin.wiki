This wiki is for the people who want to go even more in depth into the DEVIN command framework and get the most out of what it has to offer.

# Local MessageSender
When registering commands, the `Commandable` can have it's own local [MessageSender](https://github.com/xChris6041x/Devin/wiki/Core-Introduction#message-sender). This MessageSender is used when sending a message using the `CommandResult` and this MessageSender is the one that is injected (see below). 

```JAVA
public class MyPlugin extends JavaPlugin {

    @Override
    public void onEnable() {
        CommandRegistrar cr = new CommandRegistrar(this, new MessageSender());
        cr.registerCommands(new MyCommands(), new MessageSender("LOCAL", "ERROR");
    }

}
```

~~# Dependency Injection
DEVIN has it's own dependency injection system for the `Commandable` class. This was made to save more time by eliminating constructors that would just contain the plugin and/or [MessageSender](https://github.com/xChris6041x/Devin/wiki/Core-Introduction#message-sender). To inject any of these things create a public field in your class and annotate it with `@DevinInject`. Example:

```JAVA
public class MyCommands implements Commandable {

    @DevinInject
    public MyPlugin plugin;
    @DevinInject
    public MessageSender msgSender;

    @Command(struct = "add", params = { "x", "y" })
    public CommandResult add(CommandSender sender, int num1, int num2) {
        msgSender.info("I have the message sender!");
        CommandResult.success(num1 + num2 + "");
    }

}
```~~
The above is OUTDATED and should not be used.

Every `Commandable` can inject the plugin which registered it and it's `MessageSender`, but you can inject more for easy access to variables. Before you register your commands call the `CommandRegistrar#inject(Object)` method with the object that your want injected.

```JAVA
public class MyPlugin extends JavaPlugin {

    @Override
    public void onEnable() {
        SomeManager manager = new SomeManager(); // The object that will be inject.

        CommandRegistrar cr = new CommandRegistrar(this, new MessageSender());
        cr.inject(manager);
        cr.registerCommands(new MyCommands());
    }

}

////////////////////////////////////////////

public class MyCommands implements Commandable {

    @DevinInject
    SomeManager someManager;

}
```

The limitations of using the `inject` method is that all the injected objects must be of a unique class or else it will throw an `IllegalArgumentException`.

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