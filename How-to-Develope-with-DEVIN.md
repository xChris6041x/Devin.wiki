## MessageSender
The `MessageSender` is an object that you create that allows you to tell DEVIN about any info headers and error headers you have for your messages. It also shortens your code when sending messages to players or consoles because you no longer have to put your headers at the beginning of messages. The code below shows you how to build one.

```JAVA
// [INFO] is the info header and [ERROR] is the error header.
MessageSender msgSender = new MessageSender("[INFO] ", ChatColor.RED + "[ERROR] ");
```

Now that you have a `MessageSender` handy, you can now use it to send messages to players (or any other `CommandSender`), the console, or give it to other API's so they can use the same headers.

```JAVA
// Sends message to player without any headers.
msgSender.verbose(player, "Hello Player!")

// Sends a message to sender with the info header.
msgSender.info(sender, "This is important information.")

// Sends a message to sender with the error header.
msgSender.error(sender, "Critical Error!")
```
_You can omit the first argument and it will send messages to the console._

## LayeredCommandExecutor
The `LayeredCommandExecutor` allows you to easily build sub-commands without having to worry about cumbersome if statements or where in the `args` variable the actual arguments are and not the sub-command labels. Creating a LayeredCommandExecutor is very simple.

```JAVA
LayeredCommandExecutor lce = new LayeredCommandExecutor();
```

Once you have created your `LayeredCommandExecutor` you can simply register it, because it implements `CommandExecutor`. If you have a base command, then you just add it like so

```JAVA
LayeredCommandExecutor lce = new LayeredCommandExecutor(new CommandA(msgSender));

// OR

LayeredCommandExecutor lce = new LayeredCommandExecutor();
lce.setExecutor(new CommandA(msgSender));
```

Here is the `CommandA` class.

```JAVA
public class CommandA implements CommandExecutor {
    
    private MessageSender msgSender;

    public CommandA(MessageSender msgSender) {
        this.msgSender = msgSender;
    }

    @Override
    public boolean onCommand(CommandSender sender, Command cmd, String label, String[] args) {
        if(args.length == 2 && args[0].equalsIgnoreCase("hello"))
            msgSender.info(sender, "Hello " + args[1]);
        else
            msgSender.info(sender, "Where are you?");
    }

}
```

So this is pretty familiar, Trying to do a sub-commands with if statements. The next segment will introduce Command layers, which will help us organize our code a bit better.

### Command Layers
