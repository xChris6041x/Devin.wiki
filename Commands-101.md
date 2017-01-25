The most powerful aspect of DEVIN is its unique command framework. Since there is a lot to cover about how this command framework works, each concept will be explained in depth about what it does and how plugins can take advantage of it.

# Getting Started

## Features
- Commands registered per method, instead of per class.
- Registers commands with the server without `plugin.yml`.
- Uses annotations to store metadata about the command.
- Intuitive command and sub-command setup.
- Commands return a `CommandResult` instead of `boolean` for more control.
- Generates a usage string based on the metadata and method signature.
- Parses string to objects automatically with validation.
- Intuitively limits which `CommandSender`s can use commands.
- Limit who can use commands with permissions.
- Supports aliases on commands and sub-commands.

## CommandResult
`CommandResult` is what all commands need to return. This gives developers more flexibility about how errors and successes are handled. The `CommandResult` has three different types it can return: success, failed, and usage. Success just ends quietly and DEVIN doesn't have to do anything, errors must display an error message, and usage displays the command's usage. When the message is shown to the user, it shows it using the headers from the [MessageSender](https://github.com/xChris6041x/Devin/wiki/Core-Introduction#message-sender).

```JAVA
CommandResult.success(); // Successful execution.
CommandResult.failed("Oh no! An error!") // Failed to execute.
CommandResult.usage(); // Failed to execute and show usage.
```  

Success and usage can also send messages. Success uses the info header, and usage uses the error header.

```JAVA
CommandResult.success("You did it!")
CommandResult.usage("Sorry, that was wrong.")
```

The message headers can also be disabled when you send a success, error, or usage.

```JAVA
CommandResult.success("You did it!", false)
CommandResult.error("Oh no! An error!", false)
CommandResult.usage("Sorry, that was wrong.", false)
```

## ArgumentStream
The `ArgumentStream` is a class that DEVIN uses to retrieve all the arguments from a command and pass all the arguments to methods that need it. The reason why DEVIN uses the `ArgumentStream` as apposed to a `String[]` is the `ArgumentStream` can hold position data. DEVIN can then parse objects that may require more than one string argument and still know where in the stream it is.

Another reason why it's a good idea to use a `ArgumentStream` is because of it's `implode` method. This method takes all the remaining arguments after the positing and combines them into one string. This also puts the position at the end of the stream because it read through all the arguments. Imploding the stream is useful when you want the last arguments to be a message of some sort, like the tell command. Here is the implode method in action:

```JAVA
ArgumentStream stream = new ArgumentStream(new String[]{ "Hello", "world!", "What's" "up?" });
stream.implode(); // This results in "Hello world! What's up?"
```

# Creating a Command
First step to making a command is builing a class to hold all the mthods. To keep things structured this class must implement `Commandable`.

```JAVA
public class MyCommands implements Commandable {
}
```

## Command Methods
Each method in DEVIN which is going to be a command must be annotated with `@Command`. The only required field in the annotation is `struct` (short for structure). This field represents how the command will be structured, with the root command as the first string and then all sub commands separated by spaces. The structure will resemble what you would type the command without the forward slash. The command that is being executed is the last command or sub-command in the structure. Each sub command, whether it has an official method or not, will automatically have tab completion.

Methods must also follow a set of rules for the command to function:

- Must be `public`
- Must return `CommandResult`
- Must have a minimum of one parameter
- First parameter must be a `CommandSender` or any subclass of it

Here is how to build a simple _Hello World_ command.

```JAVA
public class MyCommands implements Commandable {

    @Command(struct = "hello-world")
    public CommandResult helloWorld(CommandSender sender) {
        return CommandResult.success("Hello World!");
    }

}
```

## Command Arguments
Getting information from the command is very important, and DEVIN takes obtaining information from the sender to the next level with automatically parsing (with validation), casting, and placing the argument where it needs to go in your method. It does this by looking at the commands method signature to figure out the data-type, then DEVIN puts the arguments in the same order they came in, as long as they pass validation. To make it a bit easier to understand here are a few examples:


```JAVA
/*
 * This command takes in a string and tells the sender what the string was.
 */
public class MyCommands implements Commandable {

    @Command(struct = "demo")
    public CommandResult demo(CommandSender sender, String str) {
        CommandResult.success(str);
    }

}
```
If a player would type the command `/demo hello`, it would return `hello` back to him. Here is a more complex example:

```JAVA
/*
 * This command takes in two numbers and tells the sender the sum of them.
 */
public class MyCommands implements Commandable {

    @Command(struct = "calc add")
    public CommandResult add(CommandSender sender, int num1, int num2) {
        CommandResult.success(num1 + num2 + "");
    }

}
```
This is where DEVIN makes writing commands significantly easier. All that had to be done to get a number is to tell DEVIN an `int` is needed through the methods signature. Then it automatically parses the strings into ints and calls the method with them. If a player would execute the command `/add 1 2`, it would return `3`. But if the player would execute the command `/calc add 1 hello`, it would tell the player that `hello` is not a number and display the usage. Commands are not limited to using just strings and ints, and the whole list of supported data type (by default) can be found [here](https://github.com/xChris6041x/Devin/wiki/Supported-Data-Types).

If you need access to the arguments array directly, you can use the [ArgumentStream](https://github.com/xChris6041x/Devin/wiki/Commands-101#argumentstream). This class must be the last parameter in your method.

### Naming your Arguments
Right now, the previous commands have usage strings like `/demo <arg0>` and `/add <arg0> <arg1>`. This is not very useful for players using the command. You can name your arguments using the `param` field in the `@Command` annotation. Example:

```JAVA
/*
 * This command takes in two numbers and tells the sender the sum of them.
 */
public class MyCommands implements Commandable {

    @Command(struct = "calc add", params = { "x", "y" })
    public CommandResult add(CommandSender sender, int num1, int num2) {
        CommandResult.success(num1 + num2 + "");
    }

}
```

This will now have a usage like `/calc add <x> <y>` which describes how the command should be used more clearly.

## Optional Arguments
DEVIN allows commands to have optional arguments, where if the optional argument is not present then the default is put in its place. If there is no default, then `null` is used. This means that if you make a primitive type optional, it _must_ have a default value. Required parameters cannot go after an optional parameter has been marked optional.

To make a argument optional, annotate the parameter with `@OptionalArg`. This annotation can can take one value, it's default, or it can take none implying `null`. When you add a default value to a parameter it is the string (or string array) form of that value and is parsed during registration. Example:

```JAVA
/*
 * This command tells a player a message or sends the message to his/herself.
 */
public class MyCommands implements Commandable {

    @Command(struct = "tellz", params = { "message", "prefix", "player" })
    public CommandResult add(CommandSender sender, String message, @OptionalArg("") String prefix, @OptionalArg Player player) {
        String msg = prefix + message;
        if (player == null) {
           sender.sendMessage(msg);
        }
        else {
           player.sendMessage(msg);
        }
    }

}
```

In this situation if a sender would use the command `/tellz HELLO` It would display `hello` to the sender. If the sender would use `/tellz world hello:`, it would display `hello:world` to the sender. And the last scenario is `/tellz world hello: notch`. This would display `hello:world` to `notch`.

## Player Only Commands
Making a command player only is very easy and requires very little code change. Lets take the code from the last section and make it a player only command.

```JAVA
/*
 * This command tells a player a message or sends the message to his/herself.
 */
public class MyCommands implements Commandable {

    @Command(struct = "tellz", params = { "message", "prefix", "player" })
    public CommandResult add(Player sender, String message, @OptionalArg("") String prefix, @OptionalArg Player player) {
        String msg = prefix + message;
        if (player == null) {
           sender.sendMessage(msg);
        }
        else {
           player.sendMessage(msg);
        }
    }

}
```

By making the first parameter a `Player` it guarantees that a player can only use this command. DEVIN does this by only calling the command if the `CommandSender` executing the command is the same class or subclass of the parameter. You can apply the same concept of a player only command to a console only command by making the first parameter a `ConsoleCommandSender`.

## Permissions
Commands can have multiple permissions which makes it a requirement for the command sender to have those permissions. This is done by using the permissions in the `perms` value on the command annotation. When the command is registered, it also registers all permissions in the `perms` value.

```JAVA
/*
 * This command takes in two numbers and tells the sender the sum of them.
 */
public class MyCommands implements Commandable {

    @Command(struct = "calc add", params = { "num1", "num2" }, perms = { "math", "math.add" })
    public CommandResult add(CommandSender sender, int num1, int num2) {
        CommandResult.success(num1 + num2 + "");
    }

}
```

## Aliases
Aliases are other ways the command or sub-command can be named. The name of a command is the last part of the structure, the rest of the structure remains the same. To add aliases to a command you write them in the `aliases` value.

```JAVA
/*
 * This command takes in two numbers and tells the sender the sum of them.
 */
public class MyCommands implements Commandable {

    @Command(struct = "calc add", params = { "num1", "num2" }, aliases = { "a", "+" })
    public CommandResult add(CommandSender sender, int num1, int num2) {
        CommandResult.success(num1 + num2 + "");
    }

}
```

## Description
The description (or `desc`) are used to tell the automatic [help commands](https://github.com/xChris6041x/Devin/wiki/Commands-101#help-commands) what this command is about, then this is conveyed to the users of your plugin when they use the help command.

```JAVA
/*
 * This command takes in two numbers and tells the sender the sum of them.
 */
public class MyCommands implements Commandable {

    @Command(struct = "calc add", params = { "num1", "num2" }, aliases = { "a", "+" }, desc = "Add x and y together.")
    public CommandResult add(CommandSender sender, int num1, int num2) {
        CommandResult.success(num1 + num2 + "");
    }

}
```

# Registering Commands
Registering a commands in a `Commandable` class only takes a few lines of code. First of all, commands can only be registered in the `onEnable` method of a plugin. Then a `CommandRegistrar` class must be created, taking the plugin and the [MessageSender](https://github.com/xChris6041x/Devin/wiki/Core-Introduction#message-sender) as arguments. After call the `CommandRegistrar.registerCommands(Commandable)` method with the class that has all the commands then all commands are registered with the server. 

```JAVA
public class MyPlugin extends JavaPlugin {

    @Override
    public void onEnable() {
        CommandRegistrar cr = new CommandRegistrar(this, new MessageSender("[I]", "[ERR]"));
        cr.registerCommands(new MyCommands());
    }

}
```

## Help Commands
Once you have your commands register you can add a help command. This will automatically build and paginate your help messages using the metadata from your `@Command` to build the usage. Here is how you do it:

```JAVA
public class MyPlugin extends JavaPlugin {

    @Override
    public void onEnable() {
        CommandRegistrar cr = new CommandRegistrar(this, new MessageSender("[I]", "[ERR]"));
        cr.registerCommands(new MyCommands());
        cr.registerHelpCommands();
    }

}
```

The `registerHelpCommands()` method will register a sub command "help" for each command root that is registered at the time. That said, you should register your help commands after all the commands have registered. You can now run the command `/calc help`. This will output the '/calc add <x> <y>If "help" for a sub command is not available you can also enter one in yourself.

```JAVA
public class MyPlugin extends JavaPlugin {

    @Override
    public void onEnable() {
        CommandRegistrar cr = new CommandRegistrar(this, new MessageSender("[I]", "[ERR]"));
        cr.registerCommands(new MyCommands());
        cr.registerHelpCommands("helper");
    }

}
```
