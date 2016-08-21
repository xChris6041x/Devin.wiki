# How to Develop with DEVIN
## MessageSender
The `MessageSender` is an object that you create that allows you to tell DEVIN about any info headers and error headers you have for your messages. It also shortens your code when sending messages to players or consoles because you no longer have to put your headers at the beginning of messages. The code below shows you how to build one.

```JAVA
// [INFO] is the info header and [ERROR] is the error header.
MessageSender msgSender = new MessageSender("[INFO] ", ChatColor.RED + "[ERROR] ");
```

Now that you have a `MessageSender` handy, you can now use it to send messages to players (or any other `CommandSender`), the console, or give it to other API's so they can use the same headers.

```JAVA
/*
 * You can omit the first argument and it will send 
 * the message to the console
 */
// Sends message to player without any headers.
msgSender.verbose(player, "Hello Player!")

// Sends a message to sender with the info header.
msgSender.info(sender, "This is important information.")

// Sends a message to sender with the error header.
msgSender.error(sender, "Critical Error!")
```