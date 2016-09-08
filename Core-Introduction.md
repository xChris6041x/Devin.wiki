DEVIN has a lot to offer as far as making Spigot development a lot simpler and more maintainable, so there are a few helper classes that are part of DEVIN that will be gone over in this introduction. Most of the helper classes will be referred to in other parts of the wiki, so it is a good idea to understand them.

# Message Sender
The `MessageSender` is an object that you create that allows you to tell DEVIN about any info headers and error headers you have for your messages. It also shortens your code when sending messages to `CommandSender`'s or broadcasting them because you no longer have to format your messages everytime. The code below shows you how to build one.

```JAVA
// [INFO] is the info header and [ERROR] is the error header.
MessageSender ms = new MessageSender("[INFO] ", ChatColor.RED + "[ERROR] ");
```

Now that you have a `MessageSender` handy, you can now use it to send messages to CommandSenders, broadcast messages, or give it to other API's so they can use the same message headers. Below shows you how to send messages.

```JAVA
...

// Sends message to player without any headers.
ms.send(player, "Hello Player!");

// Sends multiple messages to sender with the info header
// using variable parameters.
ms.info(sender, "This is important information.", "You get a free diamond!");

// Sends multiple message to sender with the error header
// using a String array.
String[] errors = new String[]{ "Critical Error!", "Shutting down the server" };
ms.error(sender, errors);
```

If you want to broadcast the message instead, you can also do that with the `MessageSender`.

```JAVA
// Broadcasts a message without headers.
ms.broadcast("Hello Everyone!");

// Broadcasts a message with the info headers.
ms.info("This is important.");

// Broadcasts a message with the error headers.
ms.error("Fatal error has occurred.");
```